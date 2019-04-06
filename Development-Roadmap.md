# Development Roadmap
This project will be divided up into several milestones that will be tackled sequentially in order to implement a convolutional neural network on an FPGA. The goal of this page is to provide divide up a somewhat ambitious task into smaller, realizable goals in a way that encourages focused development.

## Phase 1: Establish a baseline software implementation using Caffe
We will begin the project development by implementing a fixed network structure using the [Caffe framework](http://caffe.berkeleyvision.org/). The purpose is to develop a simple reference to guide the development of the FPGA implementation. The network scope will be kept small, probably for something simple like recognizing pictures of cats or something. The small size is required to keep the hardware implementation feasible for initial hardware development. From the software implementation, we can get the following reference points to compare against the hardware:
* Classifier performance
* Determination of the network structure
* The network weights
* Latency

## Phase 2: Implement a static neural network supporting only feedforward operation