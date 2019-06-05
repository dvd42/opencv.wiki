## OpenCV Model Zoo API

### Idea

This is a Gsoc Project that intends to add an easy-to-use, user-friendly, high-level API for OpenCV users to run inference on different Deep Neural Networks, depending on the task they perform.

### Why

The OpenCV's DNN Module allows us to run inference on a pre-trained Deep Neural Network in order to accomplish high end vision tasks with just a few lines of code. However OpenCV's model zoo needs some new additions. Models that have acquired State-of-the-art (SOTA) in different computer vision tasks are somewhat lacking in the model family that is currently listed in the OpenCV repository. This gives rise to the necessity of adding new, powerful models to the list. The goal of this project is to curate more models for ease of use by the OpenCV DNN module and put them in a place where they can be easily accessed such as LFS on Git. Moreover the lack of a high-level, user-friendly API might discourage users that lack expertise when it comes to using DNNs.

### RoadMap

#### Meeting 1.

In this meeting we discussed the model-categories that the API will cover. We chose to cover, for the moment, categories such as: **Landmark detection**, **Image Generation**, **Object detection**, **Semantic segmentation** and **Classification**. We stablished the API class structure and set the following tasks for next week:

1. Create the dnn_models module in opencv_contrib
2. Insert class skeletons, to make sure they compile as an opencv module
3. Run some smoke test for sanity.


#### Meeting 2.
In this meeting we discussed the risk of importing ONNX models into opencv, as well as the possibility of implementing some of the onnx layers/operations that might be missing in the opencv library. We also decided one model to export for each category:

* Landmark Detection: AlphaPose -> https://github.com/MVIG-SJTU/AlphaPose/tree/pytorch
* Image Generation: DeblurGan -> https://github.com/KupynOrest/DeblurGAN
* Object Detection: YOLOv3 -> https://github.com/eriklindernoren/PyTorch-YOLOv3
* Classification: Attend & Rectify -> https://github.com/prlz77/attend-and-rectify
* Semantic Segmentation: Semantic Segmentation on MIT ADE20k dataset -> https://github.com/CSAILVision/semantic-segmentation-pytorch

We set the following tasks for the next week:

1. Create this Wiki xD 
2. Check the internals of the opencv onnx importer to see how they approach to opset coverage.
3. Fix code format for the implemented classes.
