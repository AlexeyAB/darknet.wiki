### Meaning of configuration parameters

* `cfg-files` are structures of neural networks: https://github.com/AlexeyAB/darknet/tree/master/cfg
* `weights-files` are weights for these neural networks.

----

**Parameters:**

1. `[net]` section
    * `batch=1` - number of samples (images, letters, ...) which will be precossed in one batch
    * `subdivisions=1` - number of mini_batches in one batch, size `mini_batch = batch/subdivisions`, so GPU processes `mini_batch` samples at once, and the weights will be updated for `batch` samples
    * `width=416` - network size (width), so every image will be resized to the network size during Training and Detection
    * `height=416` - network size (height), so every image will be resized to the network size during Training and Detection
    * `channels=3` - network size (channels), so every image will be converted to this number of channels during Training and Detection

* For training only:

    * `momentum=0.9` - accumulation of movement, how much the history affects the further change of weights (optimizer)
    * `decay=0.0005` - a weaker updating of the weights for typical features, it eliminates dysbalance in dataset (optimizer) http://cs231n.github.io/neural-networks-3/
    * `angle=0` - randomly rotates images during training (data augmentation)
    * `saturation = 1.5` - randomly changes saturation of images during training (data augmentation)
    * `exposure = 1.5` - randomly changes exposure (brightness) during training (data augmentation)
    * `hue=.1` - randomly changes hue (color) during training (data augmentation) https://en.wikipedia.org/wiki/HSL_and_HSV

    * `learning_rate=0.001` - initial learning rate for training
    * `burn_in=1000` - initial burn_in will be processed for the first 1000 iterations
    * `max_batches = 500200` - the training will be processed for this number of iterations (batches)
    * `policy=steps` - policy for changing learning rate: `CONSTANT (default), SGDR, STEPS, STEP, SIG, EXP, POLY, RANDOM`
    * `steps=400000,450000` - 
    * `scales=.1,.1` - 