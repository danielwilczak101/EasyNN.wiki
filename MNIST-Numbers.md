<p align="center">
  <img src="https://github.com/danielwilczak101/EasyNN/blob/media/images/MnistExamples.png">
</p>


## MNIST Number:
The MNIST dataset is an acronym that stands for the Modified National Institute of Standards and Technology dataset. It is a dataset of 60,000 small square 28×28 pixel grayscale images of handwritten single digits between 0 and 9.

## EasyNN Functions:
[model](https://github.com/danielwilczak101/EasyNN/wiki/MNIST-Numbers#modelimage): Untrained model that has structure setup. Model -> Train -> Predict  
[trained_model](https://github.com/danielwilczak101/EasyNN/wiki/MNIST-Numbers#trained_modelimage): Use an EasyNN trained model to identify a test image.  
[show](https://github.com/danielwilczak101/EasyNN/wiki/MNIST-Numbers#showimageoutput_type): Shows the image as either a matplotlib graph or numpy array printout with proper width.  
[dataset](https://github.com/danielwilczak101/EasyNN/wiki/MNIST-Numbers#dataset): Grab 60,000 training image/labels and 10,000 test images/labels from EasyNN's github.  
[preprocess](https://github.com/danielwilczak101/EasyNN/wiki/MNIST-Numbers#preprocessimage): Preprocessing an image so it looks similar to the datasets images. **(STILL IN WORK)**   
[compare](https://github.com/danielwilczak101/EasyNN/wiki/MNIST-Numbers#compareimage): Compare users image, dataset image and preprocessed image. **(STILL IN WORK)**

## Model Output Dictionary:
This seems straight forward in the MNSIST Number dataset but on other datasets the number output can relate to a string. See the [MNIST Fashion dataset](#) to see an example of this.
```Python
    number_mnist_labels = {
        0: 0,
        1: 1,
        2: 2,
        3: 3,
        4: 4,
        5: 5,
        6: 6,
        7: 7,
        8: 8,
        9: 9
    }
```

# EasyNN Model Functions:

#### model(image): 
Untrained model that has structure setup. Model -> Train -> Predict
```Python
from EasyNN.dataset.mnist.number import model, dataset

# Downloads dataset to computer
train_data,train_labels,test_data,test_labels = dataset

# Trains model and use an example test image to get a prediction on an image.
print(model(test_data[0]))

```
#### trained_model(image): 
Use an EasyNN trained model to identify a test image.
```Python
from EasyNN.dataset.mnist.number import trained_model, dataset

# Downloads dataset to computer
train_data,train_labels,test_data,test_labels = dataset

# Uses the EasyNN train model on an example test image.
print(trained_model(test_data[0]))
```

#### show(image,output_type): 
Shows the image as either a matplotlib graph or numpy array printout with proper width.
```Python
show(image, "image")  # Shows image as matplotlib graph
show(image, "array")  # Shows image as numpy array print out to proper width.
```
#### dataset(): 
Grab 60,000 training image/labels and 10,000 test images/labels from EasyNN's github.
```Python
from EasyNN.dataset.mnist.number import trained_model, dataset

# Downloads dataset to computer
train_data,train_labels,test_data,test_labels = dataset

# Grab a test image from the dataset.
user_image = test_data[0]

# Use the show function to show a ploted image and array data.
show(user_image, "image")
show(user_image, "array")
```
  
#### preprocess(image):  
Preprocessing an image so it looks similar to the datasets images. (STILL IN WORK)  
```Python
from EasyNN.dataset.mnist.number import preprocess, show

# Preprocess image so it looks similar to the datasets image.
user_image = preprocess("images/user_image.jpg")

# Show the users image as matplotlib graph.
show(user_image,"image")
```

#### compare(image): 
Compare users image, dataset image and preprocessed image. (STILL IN WORK)
```Python
from EasyNN.dataset.mnist.number import compare, dataset

# Grab the dataset
train_data,train_labels,test_data,test_labels = dataset

# Path to user image.
user_image = "images/user_image.jpg"

processed_image = preprocess("user_image")

# Compare user_image, dataset image and preprocessed image.
compare(user_image,test_data[0], processed_image)
```
