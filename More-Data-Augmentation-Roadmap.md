-> Create script to scroll through our images
- Matplotlib
- Showing
  - image
  - image name
  - label

-> So we can visualize our data

-> To sanity check our data augmentation techniques. This includes:
- PyTorch transforms
- GAN generation

-> and increase the size of our dataset

=> Ultimately to improve accuracy, because the best way to improve performance is with data preprocessing.


Side note: isn't it interesting that deep learning was designed to decrease the data preprocessing time, yet we still have to do so much? I mean I guess it has decreased, but clearly this preprocessing step is automated in our brains. Can we come up with an architecture that does this automatically?

What if we could create a model that could transfer its knowledge of how objects look to other objects? Like we train it on many 3D objects, can it then look at a 2D image and "imagine" the 3D version of the objects in that image? Kind of like Google's recent rooms 3D reconstruction paper. Could we show that this model with 3D knowledge is better at classifying objects in images posed in various orientations?