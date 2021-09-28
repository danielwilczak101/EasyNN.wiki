<p align="center">
  <img src="https://github.com/danielwilczak101/EasyNN/blob/media/images/fashion_mnist_example.jpg">
</p>

## MNIST Fashion:
Fashion-MNIST is a dataset of Zalando's article images—consisting of a training set of 60,000 examples and a test set of 10,000 examples. Each example is a 28x28 grayscale image, associated with a label from 10 classes. 

## EasyNN Functions:
[model](#): Untrained model that has structure setup. Model -> Train -> Predict  
[trained_model](#): Use an EasyNN trained model to identify a test image.  
[show](#): Shows the image as either a matplotlib graph or numpy array printout with proper width.  
[dataset](#): Grab 60,000 training image/labels and 10,000 test images/labels from EasyNN's github.  
[preprocess](#): Preprocessing an image so it looks similar to the datasets images. **(STILL IN WORK)**   
[compare](#): Compare users image, dataset image and preprocessed image. **(STILL IN WORK)**

## Model Output Dictionary:
Used to translate the neural networks probability out to a string for human consumption.
```Python
fashion_mnist_labels = {
    0 :	'T-shirt/top',
    1 :	'Trouser',
    2 :	'Pullover',
    3 :	'Dress',
    4 :	'Coat',
    5 :	'Sandal',
    6 :	'Shirt',
    7 :	'Sneaker',
    8 :	'Bag',
    9 :	'Ankle boot',
}
```

# EasyNN Model Functions:

#### model(image): 
Untrained model that has structure setup. Model -> Train -> Predict
```Python
from EasyNN.dataset.mnist.fashion import model, dataset

# Downloads dataset to computer
train_data,train_labels,test_data,test_labels = dataset

# Trains model and use an example test image to get a prediction on an image.
print(model(test_data[0]))

```
#### trained_model(image): 
Use an EasyNN trained model to identify a test image.
```Python
from EasyNN.dataset.mnist.fashion import trained_model, dataset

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
from EasyNN.dataset.mnist.fashion import trained_model, dataset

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
from EasyNN.dataset.mnist.fashion import preprocess, show

# Preprocess image so it looks similar to the datasets image.
user_image = preprocess("images/user_image.jpg")

# Show the users image as matplotlib graph.
show(user_image,"image")
```

#### compare(image): 
Compare users image, dataset image and preprocessed image. (STILL IN WORK)
```Python
from EasyNN.dataset.mnist.fashion import compare, dataset

# Grab the dataset
train_data,train_labels,test_data,test_labels = dataset

# Path to user image.
user_image = "images/user_image.jpg"

processed_image = preprocess("user_image")

# Compare user_image, dataset image and preprocessed image.
compare(user_image,test_data[0], processed_image)
```
