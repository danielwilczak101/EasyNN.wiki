### Dataset to do list:

* Show images from the MNIST dataset.  
* Be able to test your own number images.  
* Show the users image when scaled to 28x28.
* Compare your image to a dataset image.
* Filter images given by the user to make them similar to the datasets images.  


### CURRENT CODE:
How the current code works for the user. 
```Python
from examples.mnist import images, labels, show, model, preprocess_input

# Process my image so its size is  28x28 and in the correct greyscale values.
my_image = preprocess_input("examples/images/four.jpg")

# Model tells me what my image is.
model(my_image)

show(my_image)


# Model tells me what the image in thedataset is.
model(images[0])

show(images[0],labels[0])
```

### Output:
```bash
Beginning dataset download:
100% [........................................................................] 11490434 / 11490434202

1-05-25 23:05:43.336356: I tensorflow/compiler/jit/xla_cpu_device.cc:41] Not creating XLA devices, tf_xla_enable_xla_devices not set
2021-05-25 23:05:43.336759: I tensorflow/core/platform/cpu_feature_guard.cc:142] This TensorFlow binary is optimized with oneAPI Deep Neural Network Library (oneDNN) to use the following CPU instructions in performance-critical operations:  AVX2 FMA
To enable them in other operations, rebuild TensorFlow with the appropriate compiler flags.
2021-05-25 23:05:43.899957: I tensorflow/compiler/mlir/mlir_graph_optimization_pass.cc:116] None of the MLIR optimization passes are enabled (registered 2)
Epoch 1/4
1875/1875 [==============================] - 2s 901us/step - loss: 0.4852 - accuracy: 0.8563 - val_loss: 17.7789 - val_accuracy: 0.9591
Epoch 2/4
1875/1875 [==============================] - 1s 690us/step - loss: 0.1518 - accuracy: 0.9560 - val_loss: 13.5507 - val_accuracy: 0.9674
Epoch 3/4
1875/1875 [==============================] - 1s 694us/step - loss: 0.1083 - accuracy: 0.9677 - val_loss: 12.7393 - val_accuracy: 0.9729
Epoch 4/4
1875/1875 [==============================] - 1s 692us/step - loss: 0.0896 - accuracy: 0.9730 - val_loss: 11.0361 - val_accuracy: 0.9772

The model believes its a: 4
```
<img width="500px" src="https://github.com/danielwilczak101/EasyNN/blob/media/images/example_output.png" />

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