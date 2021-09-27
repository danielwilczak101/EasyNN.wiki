## MNIST Number:
Basic descriptions of what these hand written functions are for.  
  
[model](#): Untrained model that has structure setup. Model -> Train -> Predict  
[trained_model](#): Use an EasyNN trained model to identify a test image.  
[show](#): Shows the image as either a matplotlib graph or numpy array printout with proper width.  
[dataset](#): Grab 10,000 training image/labels and 1,000 test images/labels from EasyNN's github.  
[preprocess](#): Still in work.  
[compare](#): Still in work.
  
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
Grab 10,000 training image/labels and 1,000 test images/labels from EasyNN's github.
```Python
from EasyNN.dataset.mnist.number import trained_model, dataset

# Downloads dataset to computer
train_data,train_labels,test_data,test_labels = dataset

# Grab a test image from the dataset.
user_image = test[0]

# Use the show function to show a ploted image and array data.
show(user_image, "image")
show(user_image, "array")
```
  
#### preprocess(image):  
Still in work.  
```Python
Still in work.
``
#### compare(image): 
Still in work.   
'''Python
Still in work.
```

### Example code:
How the current code works for the user. 
```Python
from examples.mnist import images, labels, show, model, preprocess_input

# Process my image so its size is  28x28 and in the correct greyscale values.
my_image = preprocess_input("examples/images/four.jpg")

# Model tells me what my JPEG image is.
model(my_image)
show(my_image)


# Model tells me what the image in the dataset is.
model(images[0])
show(images[0],labels[0])
```

### Output:
```bash
Beginning dataset download:
100% [........................................................................] 11490434 / 11490434202

Epoch 1/4
1875/1875 [==============================] - 2s 907us/step - loss: 0.4805 - accuracy: 0.8594 - val_loss: 16.6512 - val_accuracy: 0.9600
Epoch 2/4
1875/1875 [==============================] - 1s 698us/step - loss: 0.1435 - accuracy: 0.9565 - val_loss: 13.0058 - val_accuracy: 0.9693
Epoch 3/4
1875/1875 [==============================] - 1s 697us/step - loss: 0.1070 - accuracy: 0.9665 - val_loss: 13.1219 - val_accuracy: 0.9724
Epoch 4/4
1875/1875 [==============================] - 1s 702us/step - loss: 0.0864 - accuracy: 0.9738 - val_loss: 11.8341 - val_accuracy: 0.9778
The model believes its a: 4
Epoch 1/4
1875/1875 [==============================] - 2s 728us/step - loss: 0.5003 - accuracy: 0.8525 - val_loss: 20.0576 - val_accuracy: 0.9571
Epoch 2/4
1875/1875 [==============================] - 1s 693us/step - loss: 0.1552 - accuracy: 0.9539 - val_loss: 15.3820 - val_accuracy: 0.9688
Epoch 3/4
1875/1875 [==============================] - 1s 698us/step - loss: 0.1098 - accuracy: 0.9669 - val_loss: 12.7746 - val_accuracy: 0.9730
Epoch 4/4
1875/1875 [==============================] - 1s 691us/step - loss: 0.0892 - accuracy: 0.9720 - val_loss: 14.1590 - val_accuracy: 0.9721
The model believes its a: 5
```
  
Pre-Processed / Post-Processed image:  

<img width="420px" height="300px" align="left" src="https://github.com/danielwilczak101/EasyNN/blob/media/images/four.jpg" />  
<img width="420px" src="https://github.com/danielwilczak101/EasyNN/blob/media/images/processed_4.png" />  
<br>

Dataset image:  
<img width="500px" src="https://github.com/danielwilczak101/EasyNN/blob/media/images/dataset_5.png" />  

### FUTURE CODE:
This is what the user will see when we use the networks.

#### Pre-trained:
```Python
from EasyNN.examples.mnist import images, labels, show, model

# Shows me the first image in the dataset. Second value is optional.
show(images[0],labels[0])

# Tells me what the image is.
model(images[0])
```

#### Not trained:
```Python
from EasyNN.examples.mnist import images, labels, show
from EasyNN import Classifier

# Train several models and take the best one.
model = Classifier(images, labels)

# Shows me the first image in the dataset. Second value is optional.
show(images[0],labels[0])

# Tells me what the image is.
model(images[0])
```