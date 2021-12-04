## Sprint 1:
1. Added alot but did not setup notebook. If you want to see the code I added then just look through the [contributes part](https://github.com/danielwilczak101/EasyNN/graphs/contributors) of the the GitHub repository.

## Sprint 2 :

#### 10/25/2021:
[Fashion MNIST](https://github.com/danielwilczak101/EasyNN/wiki/MNIST-Fashion)
1. Updated fashion wiki page with fashion example.
2. Added fashion [example image](https://github.com/danielwilczak101/EasyNN/blob/datasets/mnist/fashion/examples/dress.jpg) to dataset and media to show image.

#### 10/26/2021
1. Added to and restructured the Wiki Sidebar to added needed sections.
2. Added content to the [download](https://github.com/danielwilczak101/EasyNN/wiki/Download) utility page.
3. Added content to the [show](https://github.com/danielwilczak101/EasyNN/wiki/Image-Utilitie-Show) utility page.

### 10/26/2021 - 12/03/2021
1. Updated structure of EasyNN so users have an easier way to load and save models.
2. Updated wiki on load and save.
3. Work with jack on printing of model accuracy, loss and other key components to make it easier for the user.
4. Fixed import structure on utilities.
5. Fixed show function on cifar10 example.
6. Retrained all pretrained NN's so to work with new file structure.
7. Updated wiki navbar to bring in scope of project.


### Working area:
Code that needs to be implemented.
```Python

model.plot(validation_accuracy=True, validation_loss=True, training_accuracy=True, axis="epoch")

# Always at the end of your setup
with model.save_with("xor"), model.plot_with(...):
    model.train()

model.plot()
``` 

#### Code that needs to be fixed.
```Python
    # Plot various metrics.
        # Add smooth=False for plots.
    cb.PlotValidationAccuracy(),
    cb.PlotValidationLoss(),
    cb.PlotTrainingAccuracy()

```