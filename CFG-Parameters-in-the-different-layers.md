### CFG-Parameters in the different layers

**Image processing [N x C x H x W]:**

* `[convolutional]`

    * `batch_normalize=1` - 

    * `filters=32` - 

    * `size=3` - 

    * `stride=1` - 

    * `pad=1` - 

    * `activation=leaky` - 

----

* `[maxpool]`

    * `size=2` - 

    * `stride=2` - 

----

* `[shortcut]`

    * `from=-3` - 

    * `activation=linear` - 

----

* `[upsample]`

    * `stride=2` - 

----

* `[route]`

    * `layers = -1, 61` - 

----

* `[yolo]`
    * `mask = 3,4,5` - 

    * `anchors = 10,13,  16,30,  33,23,  30,61,  62,45,  59,119,  116,90,  156,198,  373,326` - 

    * `classes=80` - 

    * `num=9` - 

    * `jitter=.3` - 

    * `ignore_thresh = .7` - 

    * `truth_thresh = 1` - 

    * `random=1` - 

----

* `[reorg]`

    * `stride=2` - 

----

* `[crnn]`

    * `batch_normalize=1` - 

    * `size=1` - 

    * `pad=0` - 

    * `output = 1024` - 

    * `hidden=1024` - 

    * `activation=leaky` - 

----

* `[conv_lstm]`

    * `batch_normalize=1` - 

    * `size=3` - 

    * `pad=1` - 

    * `output=256` - 

    * `groups=4` - 

    * `state_constrain=512` - 

    * `peephole=0` - 

    * `activation=leaky` - 

----

**Free-form data processing [Inputs]:**

* `[connected]`
    * `output=256` - 
    * `activation=leaky` - 

* `[softmax]`

----

* `[cost]`
    * `type=sse

----

* `[rnn]`
    * `batch_normalize=1` - 
    * `output = 1024` - 
    * `hidden=1024` - 
    * `activation=leaky` - 

----

* `[lstm]`
    * `batch_normalize=1` - 
    * `output = 1024` - 

----

* `[gru]`
    * `batch_normalize=1` - 
    * `output = 1024` - 



