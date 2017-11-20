In the current Project, to ensure the accuracy provided by the Naive Bayes classifier is the most ideal,we have compared it with the result from that of an ANN model for classification.

We have used the Single Layer, Multi- class , Perceptron model.

the model contains the following:

Training:
1. each word extracted as a feature using TF-IDF is used to train the model.
2. The input is weighted at random starting from 0 for the first iteration.
3. the model containd a single layer of neurons- Artificial neurons are elementary units in an artificial neural network. The artificial neuron receives one or more inputs  and sums them to produce an output.
4. the output is then run through an activation function and compared with each class, if the result is greater than or equal to the activation value of a particular class , the word is classified. 

Testing:
1. The trained machine is then run for test data set.
2. if a word is classified to the wrong class, the back propagation method is used to reduce the weight of the word, and classify the word again.

The ANN resulted in an accuracy of: 87.58% 