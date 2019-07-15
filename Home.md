## OpenCV Model Zoo API

### Idea

This is a Gsoc Project that intends to add an easy-to-use, user-friendly, high-level API for OpenCV users to run inference on different Deep Neural Networks, depending on the task they perform.

### Why

The OpenCV's DNN Module allows us to run inference on a pre-trained Deep Neural Network in order to accomplish high end vision tasks with just a few lines of code. However OpenCV's model zoo needs some new additions is not very vast. This gives rise to the necessity of adding new, powerful models to the list. The goal of this project is to curate more models for ease of use by the OpenCV DNN module and put them in a place where they can be easily accessed such as LFS on Git. Moreover the lack of a high-level, user-friendly API might discourage users that lack expertise when it comes to using DNNs.

### API UML 

You can find the API UML [here](https://drive.google.com/file/d/1ugd1TivlmpucmVlPjjsr1WHp6ZZGGXj2/view)
As you can see we tried to make the API really simple to simplify the interaction with users that may be new to the Deep Learning scheme.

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
* Semantic Segmentation: MIT ADE20k -> https://github.com/CSAILVision/semantic-segmentation-pytorch

We set the following tasks for the next week:

1. Create this Wiki xD 
2. Check the internals of the opencv onnx importer to see how they approach to opset coverage.
3. Fix code format for the implemented classes.

#### Meeting 3.

In this meeting we set the following tasks for the next week:

1. Open the following [issue](https://github.com/opencv/opencv/issues/14772) referencing how the ONNX importer approaches the opset coverage and create the following [PR](https://github.com/opencv/opencv/pull/14791).
2. Start exporting the models from PyTorch to ONNX.
3. Test if every model can be imported by OpenCV and list the unsupported ops each of them has in order to evaluate whether to change the model or not.

#### Meeting 4
In this meeting we set the following tasks for next week:

1. Implement the Instance Norm layer for the OpenCV ONNX importer in order to stablish an estimate of how long it takes to add one layer/op to the importer. This is important to estimate the amount of future work for the GSoC

#### Meeting 5
After some problems with the [PR](https://github.com/opencv/opencv/pull/14858) about the Instance Norm layer implementation we decided to wait for feedback on how to continue the implementation and carry on with the following tasks:

1. Open an [Issue](https://github.com/opencv/opencv/issues/14902) referencing the need of a Clip operation in the OpenCV ONNX importer before starting to implement the entire operation to avoid what happened with the previous PR.
2. Create a list of all the missing layers/operations which are present in the models we want to import.
3. Schedule a meeting with the Intel team which is implementing the high-level Dnn API.

#### Metting with Intel Team
Here are the notes from the meeting:
We agreed to expand the High-Level API once the new OpenCV version is out and the high-level API PR is merged by the Intel team.
We will start expanding the API with a Generative Module and a Segmentation Module. We discussed some of the problems found when importing some of the proposed models and Diego(a.k.a me) will open an Issue for each of them so that the OpenCv team can reproduce the issue and propose a solution if possible.
Lastly, Diego will make a PR on OpenCv_extra providing some test data for the instance norm implementation since combining MVN + BN did not give the desired results and open a PR with the Clip operation implementation for ONNX reusing Relu6 layer as described in this issue. 


#### Meeting 6
After some feedback on the InstanceNorm layer implementation we managed to implement it sucessfully and updated the [PR](https://github.com/opencv/opencv/pull/14858). We implemented the Clip operation as well and opened a [PR](https://github.com/opencv/opencv/pull/14959). Both of these PRs have been merged into master already. We created a list referencing the problems found when exporting each of the desired models and opened an [issue](https://github.com/opencv/opencv/issues/14984) explaining the situation. 
Lastly, we set the following tasks for the next week:

1. Start implementing the generation module for the high level API and create a small example of its usage.
2. Follow the same procedure for the segmentation module as in the task before