## Darknet (neural network framework)

YOLOv4 model zoo: https://github.com/AlexeyAB/darknet/wiki/YOLOv4-model-zoo

FAQ - frequently asked questions: [FAQ - frequently asked questions](https://github.com/AlexeyAB/darknet/wiki/FAQ---frequently-asked-questions)

Google Colab - use free GPU in Cloud for easy step-by-step examples of Detection and Training:
* Compilation and **Detection** [colab](https://colab.research.google.com/drive/12QusaaRj_lUwCGDvQNfICpa7kA7_a2dE) and [video](https://youtu.be/mKAEGSxwOAY)
* Compilation and **Training** [colab](https://colab.research.google.com/drive/1_GdoqCJWXsChrOiY8sZMr_zbr_fH-0Fg) and [video](https://youtu.be/mmj3nxGT2YQ)

### Kaggle:
* Compilation and **Detection** [Compiling And Running Darknet on Kaggle](https://www.kaggle.com/sushantiit/yolov4-detection-kaggle/notebook)

### Basic terms:

* `cfg-files` - are structures of neural networks: https://github.com/AlexeyAB/darknet/tree/master/cfg
* `weights-files` - are weights for correspond cfg-file, can be downloaded from: https://pjreddie.com/darknet/

There are several tasks that are implemented in the Darknet framework: 

* Yolo detection: https://pjreddie.com/darknet/yolo/
* ImageNet classification: https://pjreddie.com/darknet/imagenet/
* Text Generation: https://pjreddie.com/darknet/rnns-in-darknet/
* GO playing: https://pjreddie.com/darknet/darkgo-go-in-darknet/
* GAN Nightmare: https://pjreddie.com/darknet/nightmare/

### Training and Evaluation of speed and accuracy on MS COCO

1. Train Classifier on ImageNet (ILSVRC2012): https://github.com/AlexeyAB/darknet/wiki/Train-Classifier-on-ImageNet-(ILSVRC2012)

2. Train YOLOv4 Detector on MS COCO (trainvalno5k 2014) dataset: https://github.com/AlexeyAB/darknet/wiki/Train-Detector-on-MS-COCO-(trainvalno5k-2014)-dataset

3. How to evaluate accuracy and speed of YOLOv4 on MS COCO dataset: https://github.com/AlexeyAB/darknet/wiki/How-to-evaluate-accuracy-and-speed-of-YOLOv4

### Training and Evaluation on other Datasets

1. Train and Evaluate Detector on Pascal VOC (VOCtrainval 2007 2012) dataset: https://github.com/AlexeyAB/darknet/wiki/Train-and-Evaluate-Detector-on-Pascal-VOC-(VOCtrainval-2007-2012)-dataset

### Meaning of configuration parameters in the cfg-files

1. CFG-Parameters in the `[net]` section: https://github.com/AlexeyAB/darknet/wiki/CFG-Parameters-in-the-%5Bnet%5D-section

2. CFG-Parameters in the different layers: https://github.com/AlexeyAB/darknet/wiki/CFG-Parameters-in-the-different-layers

### Use Yolo v3 in other frameworks

<details><summary><b>CLICK ME</b> - Use Yolo in other frameworks</summary>

* **OpenCV-dnn** the fastest implementation for CPU (x86/ARM-Android), OpenCV can be compiled with [OpenVINO-backend](https://github.com/opencv/opencv/wiki/Intel's-Deep-Learning-Inference-Engine-backend) for running on (Myriad X / USB Neural Compute Stick / Arria FPGA), use `yolov3.weights`/`cfg` with: [C++ example](https://github.com/opencv/opencv/blob/8c25a8eb7b10fb50cda323ee6bec68aa1a9ce43c/samples/dnn/object_detection.cpp#L192-L221) or [Python example](https://github.com/opencv/opencv/blob/8c25a8eb7b10fb50cda323ee6bec68aa1a9ce43c/samples/dnn/object_detection.py#L129-L150)

* Converting Yolo v3 models to TensorFlow and OpenVINO(IR) models: https://github.com/AlexeyAB/darknet/wiki/Converting-Yolo-v3-models-to-TensorFlow-and-OpenVINO(IR)-models

    * **TensorFlow:** convert `yolov3.weights`/`cfg` files to `yolov3.ckpt`/`pb/meta`: by using [mystic123](https://github.com/mystic123/tensorflow-yolo-v3) or [jinyu121](https://github.com/jinyu121/DW2TF) projects, and [TensorFlow-lite](https://www.tensorflow.org/lite/guide/get_started#2_convert_the_model_format)
    * **Intel OpenVINO 2019 R1:** (Myriad X / USB Neural Compute Stick / Arria FPGA): read this [manual](https://software.intel.com/en-us/articles/OpenVINO-Using-TensorFlow#converting-a-darknet-yolo-model)

* **PyTorch > ONNX > CoreML > iOS** how to convert cfg/weights-files to pt-file: [ultralytics/yolov3](https://github.com/ultralytics/yolov3#darknet-conversion) and [iOS App](https://itunes.apple.com/app/id1452689527)
* **TensorRT** for YOLOv3 (-70% faster inference): [Yolo is natively supported in DeepStream 4.0](https://news.developer.nvidia.com/deepstream-sdk-4-now-available/) read [PDF](https://docs.nvidia.com/metropolis/deepstream/Custom_YOLO_Model_in_the_DeepStream_YOLO_App.pdf)
* **TVM** - compilation of deep learning models (Keras, MXNet, PyTorch, Tensorflow, CoreML, DarkNet) into minimum deployable modules on diverse hardware backends (CPUs, GPUs, FPGA, and specialized accelerators): https://tvm.ai/about
* **OpenDataCam** - It detects, tracks and counts moving objects by using Yolo: https://github.com/opendatacam/opendatacam#-hardware-pre-requisite
* **Netron** - Visualizer for neural networks: https://github.com/lutzroeder/netron

</details>