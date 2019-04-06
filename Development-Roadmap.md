# Development Roadmap
This project will be divided up into several milestones that will be tackled sequentially in order to implement a convolutional neural network on an FPGA. The goal of this page is to provide divide up a somewhat ambitious task into smaller, realizable goals in a way that encourages focused development.

## Phase 1: Establish a baseline software implementation using Caffe
We will begin the project development by implementing a fixed network structure using the [Caffe framework](http://caffe.berkeleyvision.org/). The purpose is to develop a simple reference to guide the development of the FPGA implementation. The network scope will be kept small, probably for something simple like recognizing pictures of cats or something. The small size is required to keep the hardware implementation feasible for initial hardware development. From the software implementation, we can get the following reference points to compare against the hardware:
* Classifier performance
* Determination of the network structure/parameters
* The network weights
* Latency

Once this is done, we will use [Ristretto](http://lepsucd.com/?page_id=621) to obtain a fixed point neural network. Fixed point math is much easier to implement in hardware.

## Phase 2: Implement a static neural network supporting only feedforward operation
Phase 2 is likely much longer than Phase 1 because all the pieces of the network must be built from scratch. To do a literal implementation of the CNN, we would have to implement the following modules:
* An input data buffer that contains the data to be classified.
* Individual node modules, parameterized to accept outputs from a flexible amount of inputs with associated weights. The node modules should leave hooks so that the weights can be reconfigured in preparation of eventual hardware training.
* Convolution modules, which can implement N x N kernels. The size will be determined at compile time. The kernel itself should be determined at runtime.
* A variety of dimensional reduction modules such as maxpool, average pool, etc.
* Network controller(s) that can load in the network configuration. For this phase, the network controller will use predetermined settings partially based on the results from Phase 1 such as the network weights and the kernel values.

Already I can see some issues with this approach.

