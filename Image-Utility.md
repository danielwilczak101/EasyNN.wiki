Images are a huge part of neural networks. Classification of images is a huge resource for many projects requiring some form of computer vision. EasyNN has created a image class to make converting your image into the proper form to match the dataset your using to classify. Let's get to some code.

Import to get all the functionality.
```Python
from EasyNN.utilities.image.preprocess import image
```

## Simple full example
```Python
from EasyNN.utilities.image.preprocess import image
from EasyNN.utilities.download import download
from EasyNN.examples.mnist.number.trained import model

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

# Show function is tied to a model.
model.show(image)
```

## Image Parameters
These are the current attributes that the image class allows you to modify.  

**grayscale**=True  
**invert**=True  
**process**=True  
**contrast**=30  
**resize**=(28, 28)  
**rotate**=3  





