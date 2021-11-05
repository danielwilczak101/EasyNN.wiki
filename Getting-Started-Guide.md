## **EasyNN runs on Python 3.9.7 or greater.**
* If you don't already have Python installed, you can install it here: https://www.python.org/downloads/

## Pip Installing

* EasyNN can be easily installed using pip
* Pip comes pre-installed with all Python versions after 2.7
* Once pip is installed, you can run the following line in the terminal to install EasyNN:

```bash 
$ pip3 install EasyNN
```

**If your having issues with windows installing python and not finding pip. We really like this tutorial for path changing and troubleshooting.** [https://projects.raspberrypi.org/en/projects/using-pip-on-windows](https://projects.raspberrypi.org/en/projects/using-pip-on-windows)

## Importing EasyNN

* Importing EasyNN into your .py file is as easy as adding the following line of code to the top of the file:

```Python
import EasyNN
```

## EasyNN Example
The MNIST dataset is an acronym that stands for the Modified National Institute of Standards and Technology dataset. It is a dataset of 60,000 small square 28×28 pixel grayscale images of handwritten single digits between 0 and 9. See more about the [number MNIST dataset](https://github.com/danielwilczak101/EasyNN/wiki/MNIST-Numbers). 
### Model:
```Python
from EasyNN.examples.mnist.number.trained import model

# Classify the an image in the dataset
print(model.classify(image))
```

### Dataset Example:
```Python
from EasyNN.examples.mnist.number.trained import model
from EasyNN.examples.mnist.number.data import dataset

images, labels = dataset

# Classify what the second image is in the dataset.
print(model.classify(images[1]))
```

### Dataset example output:
```
Downloading - number_parameters.npz:
[################################] 1769/1769 - 00:00:00
Downloading - number_structure.pkl:
[################################] 10700/10700 - 00:00:00
Downloading - number_dataset.npz:
[################################] 11221/11221 - 00:00:00
0
```

The downloads are only required once when using a trained model.

### Full example:
More info can be found about [converting images](https://github.com/danielwilczak101/EasyNN/wiki/Image-Utility) in the utilities section.
```Python
from EasyNN.examples.mnist.number.trained import model
from EasyNN.utilities.image.preprocess import image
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
image = image("four.jpg").format(**format_options)

print(model.classify(image))

model.show(image)
```
### Output:
```bash
Downloading - number_parameters.npz:
[################################] 1769/1769 - 00:00:00
Downloading - number_structure.pkl:
[################################] 10700/10700 - 00:00:00
Downloading - four.jpg:
[################################] 1371/1371 - 00:00:00
4
```
### Image output:
<p>
  <img width="350px" height="300px" src="https://github.com/danielwilczak101/EasyNN/blob/media/images/example_four.png">
</p>

