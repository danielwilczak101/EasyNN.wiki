## Downloading Python

* ## **EasyNN runs on Python 3.7 or greater.**
* If you don't already have Python installed, you can install it here: https://www.python.org/downloads/

## Pip Installing

* EasyNN can be easily installed using pip
* Pip comes pre-installed with all Python versions after 2.7
* But, if you don't already have pip installed, you can follow these instructions to install: [https://pip.pypa.io/en/stable/installing](https://pip.pypa.io/en/stable/installing/)

* Once pip is installed, you can run the following line in the terminal to install EasyGA:

```bash 
$ pip3 install EasyNN
```

**If your having issues with windows installing python and not finding pip. We really like this tutorial for path changing and troubleshooting.** [https://projects.raspberrypi.org/en/projects/using-pip-on-windows](https://projects.raspberrypi.org/en/projects/using-pip-on-windows)

## Importing EasyNN

* Importing EasyGA into your .py file is as easy as adding the following line of code to the top of the file:

```Python
import EasyNN
```

## EasyGA Example

```Python
from EasyNN import mnist

#model = NeuralNetwork()

#model.train()

# This will take a bit if its your first time running since it has to
# download 50MB sqlite3 file.
mnist = mnist()
mnist.random_image()

# model(image)
```

### Output
```bash
Downloading MNIST dataset:
[################################] 56148/56149 - 00:00:02
<img src="https://github.com/danielwilczak101/EasyNN/blob/media/images/example_number_2.png">
```