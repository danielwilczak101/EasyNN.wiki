## Downloading Python

* ## **EasyNN runs on Python 3.9.7 or greater.**
* If you don't already have Python installed, you can install it here: https://www.python.org/downloads/

## Pip Installing

* EasyNN can be easily installed using pip
* Pip comes pre-installed with all Python versions after 2.7
* But, if you don't already have pip installed, you can follow these instructions to install: [https://pip.pypa.io/en/stable/installing](https://pip.pypa.io/en/stable/installing/)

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
```Python
from EasyNN.dataset.mnist.number import trained_model, dataset

# Downloads dataset to computer
train_data,train_labels,test_data,test_labels = dataset

# Uses the EasyNN train model on an example test image.
print(trained_model(test_data[0]))
```

### Output
```bash
Downloading Trained MNIST model...
Download complete.
Downloading number_train-images-idx3-ubyte.gz...
Downloading number_t10k-images-idx3-ubyte.gz...
Downloading number_train-labels-idx1-ubyte.gz...
Downloading number_t10k-labels-idx1-ubyte.gz...
Download complete.
Save complete.
7
```