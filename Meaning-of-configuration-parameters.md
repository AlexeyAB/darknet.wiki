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

    * `inputs=256` - network size (inputs) is used for non-image data: letters, prices, any custom data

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

    * `steps=8000,9000` - steps for `policy=steps`, at these numbers of iterations the learning rate will be multiplied by `scales` factor

    * `scales=.1,.1` - scales for `policy=steps`, f.e. if `steps=8000,9000` and the current iteration number is `10000` then `current_learning_rate = learning_rate * scales[0] * scales[1] = 0.001 * 0.1 * 0.1 = 0.00001`

For training Recurrent networks:
* Object Detection/Tracking on Video - if are used `[conv-lstm]` or `[crnn]` layers in additional to [connected] and `[convolutional]` layers
* Text generation - if are used `[lstm]` or `[rnn]` layers in additional to [connected] layers

    * `track=1` - if is set `1` then the training will be performed in Recurrents-tyle for image sequences

    * `time_steps=16` - training will be performed for a random image sequence that contains 16 images from `train.txt` file 
        * for `[convolutional]`-layers: `mini_batch = time_steps*batch/subdivisions`
        * for `[conv_lstm]`-recurrent-layers: `sequence=16` and `mini_batch = batch/subdivisions`

    * `augment_speed=3` - if set `3` then can be used each `1st, 2nd or 3rd` image randomly, i.e. can be used 16 images with indexes `0, 1, 2, ... 15` or `110, 113, 116, ... 155` from `train.txt` file

    * `sequential_subdivisions=8` - lower value increases the sequence of images, so if `time_steps=16 batch=16 sequential_subdivisions=8`, then will be loaded `time_steps*batch/sequential_subdivisions = 16*16*8 = 32` sequential images with the same data-augmentation, so the model will be trained for sequence of 32 video-frames

    * `seq_scales=0.5, 0.5` - increasing sequence of images at some steps, the coefficients to which the original `sequential_subdivisions` value will be multiplied (and `batch` will be dividied, so the weights will be updated rarely) at correspond `steps` if is used `policy=steps` or `policy=sgdr`

