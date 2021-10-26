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
model.labels = {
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








