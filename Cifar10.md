<p align="center">
  <img src="https://github.com/danielwilczak101/EasyNN/blob/media/images/cifar10_example.png">
</p>

## MNIST Fashion:
The CIFAR-10 dataset consists of 60000 32x32 colour images in 10 classes, with 6000 images per class. There are 50000 training images and 10000 test images. 

## EasyNN Functions:
[model](#): Untrained model that has structure setup. Model -> Train -> Predict  
[trained_model](#): Use an EasyNN trained model to identify a test image.  
[show](#): Shows the image as either a matplotlib graph or numpy array printout with proper width.  
[dataset](#): Grab 50000 training image/labels and 10,000 test images/labels from EasyNN's github.  
[preprocess](#): Preprocessing an image so it looks similar to the datasets images. **(STILL IN WORK)**   
[compare](#): Compare users image, dataset image and preprocessed image. **(STILL IN WORK)**

## Model Output Dictionary:
Used to translate the neural networks probability out to a string for human consumption.
```Python
cifar10_labels = {
    0: "airplane",
    1: "automobile",
    2: "bird",
    3: "cat",
    4: "deer",
    5: "dog",
    6: "frog",
    7: "horse",
    8: "ship",
    9: "truck"
}
```

# EasyNN Model Functions:

#### model(image): 
Untrained model that has structure setup. Model -> Train -> Predict
```Python
from EasyNN.dataset.cifar.cifar10 import model, dataset

# Downloads dataset to computer
train_data,train_labels,test_data,test_labels = dataset

# Trains model and use an example test image to get a prediction on an image.
print(model(test_data[0]))

```
#### trained_model(image): 
Use an EasyNN trained model to identify a test image.
```Python
from EasyNN.dataset.cifar.cifar10 import trained_model, dataset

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
from EasyNN.dataset.cifar.cifar10 import trained_model, dataset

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
from EasyNN.dataset.cifar.cifar10 import preprocess, show

# Preprocess image so it looks similar to the datasets image.
user_image = preprocess("images/user_image.jpg")

# Show the users image as matplotlib graph.
show(user_image,"image")
```

#### compare(image): 
Compare users image, dataset image and preprocessed image. (STILL IN WORK)
```Python
from EasyNN.dataset.cifar.cifar10 import compare, dataset

# Grab the dataset
train_data,train_labels,test_data,test_labels = dataset

# Path to user image.
user_image = "images/user_image.jpg"

processed_image = preprocess("user_image")

# Compare user_image, dataset image and preprocessed image.
compare(user_image,test_data[0], processed_image)
```






