# Description of the Application's Convolutional Neural Network

## Introduction

The CNN is built on the Keras machine learning library. It's main purpose is to learn ballistocardiograph signal data that pertains to heart failure and classify a certain percentage of heart risk failure in different people. These results will feed into the application's larger purpose of classification and cross-analysis that can help determine correlations between personal attributes (weight, ethnic background, lifestyle factors, etc) and risks for heart failure. 

## Convolutional Neural Network Overview

Convolutional neural networks implement a combination of convolutional and traditional fully-connected neural network operations toward such tasks as classification per a supervised learning routine. To that end there can be considered to be three main phases of the network: convolutional feed-forward, fully-connected feed-forward, and back-propagation. 

### Convolutional Feed-Forward

This phase can be further partitioned into a smaller set of operations: convolutional filtering, non-linear activation processing, and pooling. Pooling is an optional but common operation used towards optimization of either the convolutional phase and/or the data. 

Convolution involves a particular number of filters depending on the dimensions of the data. For instance a color image based on the Red-Green-Blue (RGB) spectrum could be said to have three dimensions. This would warrant at least three filters (possibly even more pending the inclusion of other factors). Typically these filters are three dimensional matrices whose values serve as weights in the same capacity as a traditional neural network. These filters are applied over the data in an ongoing cross-product operation. The input data is typically an image that has been converted into a tensor or matrix of values. The filter will move a step at a time in a movement that is sometimes referred to as a stride. This stride will see the filter be placed a certain number of matrix indices forward (left-to-right / top-to-bottom) over top the input matrix/tensor. A cross-product of the filter weights and those overlapping input tensor values are performed. The result is then added to what is referred to as a feature map which is the output of the convolutional layer. This process is repeated for each filter to produce a feature map per each filter. In order for a feature map to properly represent the input tensor, the filter often needs to go beyond the tensor around its external indices. As such, it is often the case that the tensors are padded with a certain number of external layers of zeros depending on the size of the kernel/filter. 

After the process of convolution has been performed, each value of the feature maps is run through a non-linear activation function which produces an energy level or level of recognition to which the feature value is relevant to a classification. Essentially, the feature map values will be replaced with these activation results. There are different types of non-linear activation functions such as sinusoidal, hyperbolic tangent, and rectified linear unit activation (ReLU). ReLU is commonly used within convolutional neural networks. 

The two operations of convolution and activation are often repeated in convolutional blocks so as to better compensate for the multiple features that may exist within the data. Output from one block would then be input into the next. This largely mimics the general feed-forward operation of neural networks. 

The third, optional but common, operation is pooling. This reduces the outputs into a size that either better fits the fully-connected layer phase or provides some form of optimization. This reduction sees a feature map get subdivided into multiple sections of feature map values who undergo an operation that merges the values into one. One common pooling operation is max-pooling which will take a particular section of values within a feature map and take the largest value as the new value which will replace that section. Other pooling operations include aggregate pooling and Gaussian pooling. 

### Fully-Connected Feed-Forward 

During this phase, the network works in much the same way as a neural network and can include multiple fully-connected layers. This involves the flattening of the feature maps into one-dimensional arrays which are then fed into an initial fully connected layer that reflects the size of the spooled data. Much as in the case of a typical neural network, these input values are cross-multiplied into an array of weights before being run into non-linear activation functions. The outputs become the inputs for a following layer. Typically there would need to be an output layer to produce final results reflective of the number of classes that are to be determined. These final layer outputs are then applied to a loss function which produces the final results. These results can then be applied to a loss or error function which determines the networks level of accuracy. The level of error/loss becomes a major input to the back-propagation phase which is key to the networks learning. 

### Back-Propagation

Back-propagation involves an updating of all weights involved within the network, going back one preceding layer at a time. At each preceding layer, a new stochastic gradient is calculated from the accumulated results produced from previous back-propagation results. This gradient is then used to update the weights at that layer. This process includes weights within the fully-connected layer as well as the weights within each of the filters in the convolutional blocks. This process involve a learning rate to produce better results as it is sometimes the case that the process occurs too slowly or too quickly. 

## Application CNN Overview

Our application's convolutional neural network uses the Keras library for quicker, more streamlined implementation. Reflective of the signal data that we are working with, the network is a one-dimensional CNN. This seems counter-intuitive given that a CNN has a reputation with multi-dimensional data, but it is for this reputation that a CNN is seen as having powerful classification results with 1D data as seen in a number of previous studies. Currently the number of convolutional blocks are undecided. But a convolutional block takes the current form.

`model.add(Conv1D(filters=1, kernel_size=3, activation='relu', input_shape=(100, 1)))`

A model or class template is used. This line of code adds one convolutional block to the network consisting of one filter per the 1D aspect of the data, a kernel which is a 1x3 matrix (subject to change), a default padding of 1 (subject to change), and a ReLU activation function to be used. The input shape is also something of a placeholder, but as seen is a 1D array. 

Keras also features an optimization function called Dropout() which adds zeros to the resulting feature maps so as to better avoid the possibility of over-fitting. 

`model.add(Dropout(0.5))`

The Keras library consists of a number of pooling functions, but we are settled on the max-pooling function with a window size of 2 (essentially halving the result). 

`model.add(MaxPooling1D(pool_size=2))`

Next the result is flattened. In our case, this just shifts the dimensions for the fully-connected layers. We are only working with the one dimension which is the power readings for the BCG signal. 

`model.add(Flatten())`

This result is then fed into the fully-connected layers which carry out the final classification. In Keras this translates to their Dense() function whose parameters include the number of outputs and the activation function to be used. 

`model.add(Dense(100, activation='relu'))`

The loss or error is derived from the Keras compile() function. The parameter for the optimizer is "adam" which involves the aspect of determining the stochastic gradient descent. 

`model.compile(loss='categorical_crossentropy', optimizer='adam', metrics=['accuracy'])`

Back-propagation is handled with the fit() function. This same function will direct the network to do additional feed-forward routines based on the previous layout and the number of epochs specified. Verbose is simply an optional feature, which displays a progress bar of the learning process. 

`model.fit(trainingData, trainingLabels, epochs=epochs, batch_size=batch_size, verbose=verbose)`

Accuracy can be stored in a number of ways per the Keras evaluate() function. 

`accuracy = model.evaluate(testData, testLabels, batch_size=batch_size, verbose=verbose)`

Naturally there is more beyond these core operations. Much processing of the data going in and refinement of the results going out is being developed. 