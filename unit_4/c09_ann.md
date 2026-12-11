# Chapter 9: Artificial Neural Networks (ANN) — Fundamentals and Learning Process

## Learning Objectives

After studying this chapter, students should be able to:

1. Explain the basic idea and biological inspiration of artificial neural networks.
2. Describe an artificial neuron using inputs, weights, bias and an activation function.
3. Explain how a neural network without a hidden layer produces an output.
4. Describe the architecture and working of a neural network with one hidden layer.
5. Identify suitable activation and loss functions for binary classification, multiclass classification and regression.
6. Explain forward propagation, backpropagation and gradient descent.
7. Understand the role of learning rate, epochs and batch size.
8. Implement a simple neural network and observe how its weights are updated during training.

---

## 9.1 Introduction to Artificial Neural Networks

An Artificial Neural Network (ANN) is a machine learning model inspired by the way biological nervous systems process information. It consists of interconnected computational units called artificial neurons. These neurons receive information, perform calculations and pass their outputs to other neurons.

In a biological nervous system, neurons receive signals through their connections, process those signals and transmit responses. An artificial neural network uses a simplified mathematical model of this process. It does not reproduce the full complexity of the human brain; instead, it uses mathematical operations to learn relationships between input variables and output values.

ANNs are used in many applications, including:

- Classification of customers, transactions and images.
- Prediction of numerical quantities such as prices and demand.
- Recognition of patterns in speech and text.
- Detection of unusual or abnormal observations.
- Forecasting and decision-support systems.

### 9.1.1 Basic structure of an ANN

A neural network is generally organised into layers:

1. **Input layer:** Receives the input features.
2. **Hidden layer or layers:** Processes information through weighted connections and activation functions.
3. **Output layer:** Produces the final prediction.

A network may contain no hidden layer, one hidden layer or multiple hidden layers. A network with multiple hidden layers is commonly described as a deep neural network.

The number of neurons and layers depends on the problem being solved.

---

## 9.2 The Artificial Neuron

An artificial neuron is the basic computational unit of an ANN. It receives one or more input values and combines them using weights and a bias.

Suppose a neuron receives the inputs:

$$
x_1, x_2, \ldots, x_n
$$

Each input is associated with a weight:

$$
w_1, w_2, \ldots, w_n
$$

The neuron first calculates a weighted sum and adds a bias.

$$
z = \sum_{i=1}^{n} w_i x_i + b
$$

The weighted sum can also be written as:

$$
z = w_1x_1+w_2x_2+\cdots+w_nx_n+b
$$

The value of $z$ is passed through an activation function.

$$
a=f(z)
$$

Here:

- $x_i$ represents an input feature.
- $w_i$ represents the weight associated with an input.
- $b$ is the bias.
- $z$ is the weighted sum.
- $f$ is the activation function.
- $a$ is the output of the neuron.

### 9.2.1 Role of weights

Weights determine how strongly individual input features influence a neuron's calculation.

A large positive weight increases the weighted sum when its corresponding input is positive. A negative weight decreases the weighted sum. A weight close to zero indicates that the corresponding input has relatively little influence on that neuron's calculation.

Weights are learned from the training data. They are not usually specified as the final values in advance.

### 9.2.2 Role of bias

Bias is an additional parameter added to the weighted sum. It allows the neuron to shift its activation independently of the input values.

Without a bias, the weighted sum is forced to be zero whenever all inputs are zero. A bias gives the neuron additional flexibility.

### 9.2.3 Weighted sum: numerical example

Suppose a neuron receives two inputs:

$$
x_1=2,\qquad x_2=3
$$

Let the weights and bias be:

$$
w_1=0.4,\qquad w_2=0.5,\qquad b=-0.2
$$

The weighted sum is:

$$
z=(0.4)(2)+(0.5)(3)-0.2
$$

$$
z=0.8+1.5-0.2=2.1
$$

The value $2.1$ is passed to the selected activation function to obtain the neuron's output.

---

## 9.3 A Neural Network Without a Hidden Layer

A neural network without a hidden layer connects the input layer directly to the output layer. The output neuron receives the input features, calculates a weighted sum and applies an output activation function.

For two input features, the calculation is:

$$
z=w_1x_1+w_2x_2+b
$$

The predicted output is:

$$
\hat{y}=g(z)
$$

Here, $g$ is the output activation function.

For binary classification, the sigmoid function can be used to convert the weighted sum into a value between 0 and 1.

### 9.3.1 Example: predicting whether a student passes

Suppose a simple model uses two input features:

- $x_1$: Study hours (scaled).
- $x_2$: Attendance (scaled).

Assume the model has learned the following parameters:

$$
w_1=1.2,\qquad w_2=0.8,\qquad b=-1.0
$$

For a student with:

$$
x_1=0.7,\qquad x_2=0.8
$$

The weighted sum is:

$$
z=(1.2)(0.7)+(0.8)(0.8)-1.0
$$

$$
z=0.84+0.64-1.0=0.48
$$

Apply the sigmoid function:

$$
\sigma(z)=\frac{1}{1+e^{-z}}
$$

Therefore:

$$
\hat{y}=\frac{1}{1+e^{-0.48}}\approx 0.618
$$

The model predicts a probability of approximately 0.618 for the positive class. If the classification threshold is 0.5, the predicted class is 1 (pass).

The weights and bias in this example are assumed values used to demonstrate prediction. In actual model training, they are learned from the training data.

### 9.3.2 Connection with logistic regression

A network with no hidden layer and a sigmoid output has the same basic mathematical form as logistic regression:

$$
\hat{y}=\sigma(w^Tx+b)
$$

Both models calculate a linear combination of the input features and convert it into a probability using the sigmoid function.

A network without a hidden layer cannot learn the nonlinear intermediate representations that a hidden layer can provide. This is one reason hidden layers are introduced.

---

## 9.4 Neural Network with One Hidden Layer

A neural network with one hidden layer contains three main stages:

1. Input layer.
2. Hidden layer.
3. Output layer.

The input layer receives the features. The hidden layer performs intermediate calculations. The output layer generates the final prediction.

Consider a network with:

- Two input features.
- Two hidden neurons.
- One output neuron.

This architecture is commonly represented as a 2–2–1 network.

### 9.4.1 Calculation in the hidden layer

Each hidden neuron receives the input features and calculates its own weighted sum.

For the first hidden neuron:

$$
z_1^{(1)}=w_{11}^{(1)}x_1+w_{21}^{(1)}x_2+b_1^{(1)}
$$

For the second hidden neuron:

$$
z_2^{(1)}=w_{12}^{(1)}x_1+w_{22}^{(1)}x_2+b_2^{(1)}
$$

The hidden neurons apply an activation function:

$$
a_1^{(1)}=f(z_1^{(1)})
$$

$$
a_2^{(1)}=f(z_2^{(1)})
$$

The hidden-layer outputs become inputs to the output neuron.

### 9.4.2 Calculation in the output layer

The output neuron calculates:

$$
z^{(2)}=w_1^{(2)}a_1^{(1)}+w_2^{(2)}a_2^{(1)}+b^{(2)}
$$

The final prediction is:

$$
\hat{y}=g(z^{(2)})
$$

The functions $f$ and $g$ represent the activation functions used in the hidden and output layers. They may be different depending on the problem.

### 9.4.3 Why is a hidden layer useful?

A hidden layer allows the network to learn intermediate combinations of input features. When nonlinear activation functions are used, the network can represent nonlinear relationships between inputs and outputs.

For example, a network with a hidden layer can learn the XOR relationship, which cannot be represented by a single linear decision boundary.

Adding more neurons or layers increases the network's capacity, but it also increases the number of parameters and may increase the risk of overfitting.

---

## 9.5 Activation Functions

An activation function transforms the weighted sum calculated by a neuron.

Without nonlinear activation functions in the hidden layers, stacking multiple layers of weighted sums would still result in an overall linear transformation. Nonlinear activation functions allow a neural network to learn more complex relationships.

### 9.5.1 Sigmoid function

The sigmoid function is defined as:

$$
\sigma(z)=\frac{1}{1+e^{-z}}
$$

Its output lies between 0 and 1.

Common use:

- Output layer for binary classification.
- Produces a probability-like score for the positive class.

For example, an output of 0.85 can be interpreted as a predicted probability of 85% for the positive class, provided the model's probability estimates are appropriately calibrated.

### 9.5.2 Hyperbolic tangent (tanh)

The tanh function is:

$$
\tanh(z)=\frac{e^z-e^{-z}}{e^z+e^{-z}}
$$

Its output lies between -1 and 1.

It is zero-centred and has been used in hidden layers. However, for many modern feedforward networks, ReLU is a common default choice for hidden layers.

### 9.5.3 Rectified Linear Unit (ReLU)

The ReLU function is:

$$
f(z)=\max(0,z)
$$

It returns zero for negative inputs and returns the input itself for positive inputs.

ReLU is widely used in hidden layers because it is simple to calculate and helps reduce some problems associated with saturating activation functions.

### 9.5.4 Softmax function

The softmax function converts a set of output scores into values that sum to 1.

For class $i$:

$$
\operatorname{Softmax}(z_i)=
\frac{e^{z_i}}{\sum_{j=1}^{K}e^{z_j}}
$$

Here, $K$ is the number of classes.

Softmax is commonly used in the output layer for mutually exclusive multiclass classification.

### 9.5.5 Linear activation function

The linear activation function is:

$$
f(z)=z
$$

It does not transform the weighted sum.

A linear output is commonly used in regression when the target can take a continuous numerical value.

### 9.5.6 Comparison of activation functions

| Activation function | Output range | Common application |
|:---|:---|:---|
| Sigmoid | 0 to 1 | Binary classification output |
| Tanh | -1 to 1 | Hidden layers in some networks |
| ReLU | 0 to infinity | Hidden layers |
| Softmax | Each output is between 0 and 1; outputs sum to 1 | Multiclass classification output |
| Linear | Negative infinity to positive infinity | Regression output |

The choice of activation function depends on the layer's purpose and the type of prediction problem.

---

## 9.6 Loss Functions

A loss function measures the difference between the actual target values and the predictions made by the model.

During training, the network attempts to adjust its weights and biases to reduce the loss.

The choice of loss function depends on the machine learning problem.

### 9.6.1 Mean Squared Error (MSE)

Mean Squared Error is commonly used for regression.

$$
MSE=\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat{y}_i)^2
$$

Here:

- $y_i$ is the actual value.
- $\hat{y}_i$ is the predicted value.
- $n$ is the number of observations.

The differences are squared, so larger errors receive greater penalties.

Example:

| Observation | Actual value | Predicted value | Squared error |
|:---:|---:|---:|---:|
| 1 | 10 | 12 | 4 |
| 2 | 15 | 13 | 4 |
| 3 | 20 | 19 | 1 |

$$
MSE=\frac{4+4+1}{3}=3
$$

### 9.6.2 Binary Cross-Entropy

Binary cross-entropy is commonly used for binary classification when the output layer uses sigmoid activation.

$$
L=-\frac{1}{n}\sum_{i=1}^{n}
\left[
y_i\log(\hat{y}_i)
+(1-y_i)\log(1-\hat{y}_i)
\right]
$$

Here, $y_i$ is either 0 or 1, and $\hat{y}_i$ is the predicted probability of class 1.

The loss becomes large when the model assigns a low probability to the actual class.

### 9.6.3 Categorical Cross-Entropy

Categorical cross-entropy is commonly used for multiclass classification when the target is represented using one-hot encoded class labels and the output layer uses softmax activation.

$$
L=-\sum_{i=1}^{K}y_i\log(\hat{y}_i)
$$

Here:

- $K$ is the number of classes.
- $y_i$ is the actual indicator value for class $i$.
- $\hat{y}_i$ is the predicted probability for class $i$.

For a dataset, the losses are averaged over the observations.

### 9.6.4 Sparse categorical cross-entropy

Sparse categorical cross-entropy is another commonly used loss function for multiclass classification. It is suitable when the actual class labels are represented as integer values rather than one-hot encoded vectors.

For example, three classes may be represented as 0, 1 and 2.

### 9.6.5 Comparison of loss functions

| Loss function | Typical problem | Common output activation |
|:---|:---|:---|
| Mean Squared Error | Regression | Linear |
| Binary Cross-Entropy | Binary classification | Sigmoid |
| Categorical Cross-Entropy | Multiclass classification | Softmax |
| Sparse Categorical Cross-Entropy | Multiclass classification with integer labels | Softmax |

The table shows common combinations. Other combinations may be appropriate depending on the target representation, model design and software implementation.

---

## 9.7 ANN for Different Machine Learning Problems

The output layer and loss function must be selected according to the prediction problem.

### 9.7.1 Binary classification

Binary classification involves predicting one of two possible classes.

Examples:

- Loan default or no default.
- Pass or fail.
- Fraudulent or non-fraudulent transaction.
- Disease present or absent.

Typical network configuration:

- Output neurons: 1.
- Output activation: Sigmoid.
- Loss function: Binary cross-entropy.

The output is a value between 0 and 1. A threshold, often 0.5, can be used to convert the predicted probability into a class label.

### 9.7.2 Multiclass classification

Multiclass classification involves predicting one class from more than two mutually exclusive classes.

Examples:

- Classifying a flower into one of three species.
- Identifying a handwritten digit from 0 to 9.
- Classifying a transaction into one of several categories.

Typical network configuration:

- Output neurons: One for each class.
- Output activation: Softmax.
- Loss function: Categorical cross-entropy or sparse categorical cross-entropy.

The softmax outputs represent class probabilities and sum to 1. The class with the highest predicted probability is selected as the predicted class.

### 9.7.3 Regression

Regression involves predicting a continuous numerical value.

Examples:

- Predicting house prices.
- Estimating electricity consumption.
- Predicting temperature.
- Forecasting sales.

Typical network configuration:

- Output neurons: One for a single target variable.
- Output activation: Linear.
- Loss function: Mean Squared Error.

For multiple continuous target variables, the output layer can contain more than one neuron.

### 9.7.4 Comparison of ANN configurations

| Component | Binary classification | Multiclass classification | Regression |
|:---|:---|:---|:---|
| Output neurons | 1 | Number of classes | Number of target variables |
| Output activation | Sigmoid | Softmax | Linear (commonly) |
| Loss function | Binary cross-entropy | Categorical or sparse categorical cross-entropy | Mean Squared Error (commonly) |
| Prediction | Probability for positive class | Probability for each class | Numerical value |

---

## 9.8 Learning Process in an Artificial Neural Network

An ANN learns by adjusting its weights and biases to reduce the loss on the training data.

The learning process involves four major stages:

1. Forward propagation.
2. Loss calculation.
3. Backpropagation.
4. Weight and bias updates.

These stages are repeated during training.

### 9.8.1 Forward propagation

Forward propagation is the process of passing input data through the network to calculate its prediction.

For a network with one hidden layer:

**Hidden layer**

$$
Z^{(1)}=XW^{(1)}+b^{(1)}
$$

$$
A^{(1)}=f(Z^{(1)})
$$

**Output layer**

$$
Z^{(2)}=A^{(1)}W^{(2)}+b^{(2)}
$$

$$
\hat{Y}=g(Z^{(2)})
$$

Here, $W^{(1)}$ and $W^{(2)}$ represent weight matrices, while $b^{(1)}$ and $b^{(2)}$ represent bias vectors.

The output $\hat{Y}$ contains the model's predictions.

### 9.8.2 Loss calculation

After forward propagation, the predicted values are compared with the actual target values using a suitable loss function.

For example, in binary classification, binary cross-entropy can be used.

The calculated loss indicates how far the predictions are from the actual values according to the selected loss function.

### 9.8.3 Backpropagation

Backpropagation is the process of calculating how the loss changes with respect to the weights and biases in the network.

It uses the chain rule of differentiation to calculate gradients, starting from the output layer and moving backwards towards the input layer.

For a sigmoid output neuron with binary cross-entropy loss, the output-layer error term for a single observation is:

$$
\delta^{(2)}=\hat{y}-y
$$

For a batch of $n$ observations, the gradients are averaged over the batch.

The hidden-layer error is calculated using the output-layer error and the weights connecting the hidden and output layers.

For a sigmoid hidden activation:

$$
\delta^{(1)}
=
\left(\delta^{(2)}(W^{(2)})^T\right)
\odot A^{(1)}\odot(1-A^{(1)})
$$

Here, $\odot$ represents element-wise multiplication.

Backpropagation calculates the gradients needed to update the network parameters. It does not itself update the weights.

### 9.8.4 Gradient descent and weight updates

Gradient descent is an optimization method used to update the weights and biases in a direction that reduces the loss.

The weight update rule is:

$$
W_{\text{new}}=
W_{\text{old}}-\eta\frac{\partial L}{\partial W}
$$

The bias update rule is:

$$
b_{\text{new}}=
b_{\text{old}}-\eta\frac{\partial L}{\partial b}
$$

Here:

- $L$ is the loss.
- $\eta$ is the learning rate.
- $\frac{\partial L}{\partial W}$ is the gradient of the loss with respect to the weights.
- $\frac{\partial L}{\partial b}$ is the gradient of the loss with respect to the biases.

The gradient indicates the direction and rate of change of the loss. Gradient descent moves the parameters in the opposite direction of the gradient.

### 9.8.5 Complete learning cycle

The training cycle can be summarised as follows:

1. Initialise weights and biases.
2. Pass the training data through the network.
3. Calculate the predicted outputs.
4. Calculate the loss.
5. Apply backpropagation to calculate gradients.
6. Update weights and biases using gradient descent.
7. Repeat the process until the specified training is complete or a stopping condition is reached.

---

## 9.9 Important Training Parameters

### 9.9.1 Learning rate

The learning rate controls the size of each parameter update.

A very small learning rate may make training slow. A very large learning rate may cause unstable updates or prevent the loss from decreasing consistently.

The learning rate is commonly represented by $\eta$.

### 9.9.2 Epoch

An epoch is one complete pass through the entire training dataset.

If a model is trained for 100 epochs, the training algorithm processes the training dataset 100 times.

### 9.9.3 Batch size

Batch size is the number of observations processed before the model updates its parameters.

Common training approaches include:

- **Batch gradient descent:** Uses the entire training dataset for one parameter update.
- **Stochastic gradient descent:** Uses one observation for each parameter update.
- **Mini-batch gradient descent:** Uses a subset of observations for each parameter update.

Mini-batch gradient descent is widely used in practical neural network training.

### 9.9.4 Weights and biases

Weights and biases are trainable parameters. Their values are adjusted during training to reduce the loss.

### 9.9.5 Number of hidden neurons

The number of neurons in a hidden layer affects the model's capacity to learn relationships.

Too few neurons may limit the model's ability to learn the patterns in the data. Too many neurons may increase computational cost and the risk of overfitting.

The appropriate architecture depends on the dataset and the complexity of the problem.

---

## 9.10 Practical Implementation: Backpropagation Using NumPy

In this practical, a small neural network is implemented from scratch using NumPy. The objective is to understand how forward propagation, loss calculation, backpropagation and gradient descent work together.

### 9.10.1 Problem statement

We will train a neural network to learn the XOR relationship.

| Observation | $x_1$ | $x_2$ | Target ($y$) |
|:---:|---:|---:|---:|
| 1 | 0 | 0 | 0 |
| 2 | 0 | 1 | 1 |
| 3 | 1 | 0 | 1 |
| 4 | 1 | 1 | 0 |
| 5 | 0 | 0 | 0 |
| 6 | 0 | 1 | 1 |
| 7 | 1 | 0 | 1 |
| 8 | 1 | 1 | 0 |
| 9 | 0 | 1 | 1 |
| 10 | 1 | 0 | 1 |

The network architecture is:

- Input layer: 2 neurons.
- Hidden layer: 2 neurons.
- Output layer: 1 neuron.
- Hidden activation: Sigmoid.
- Output activation: Sigmoid.
- Loss function: Binary cross-entropy.
- Optimization: Full-batch gradient descent.

### 9.10.2 Python code

```python
import numpy as np

# 1. Dataset: 10 observations
X = np.array([
    [0, 0],
    [0, 1],
    [1, 0],
    [1, 1],
    [0, 0],
    [0, 1],
    [1, 0],
    [1, 1],
    [0, 1],
    [1, 0]
], dtype=float)

y = np.array([
    [0], [1], [1], [0], [0],
    [1], [1], [0], [1], [1]
], dtype=float)

# 2. Initialize weights and biases
np.random.seed(7)

W1 = np.random.randn(2, 2)
b1 = np.zeros((1, 2))

W2 = np.random.randn(2, 1)
b2 = np.zeros((1, 1))

learning_rate = 1.0
epochs = 5000
n = len(X)

# 3. Sigmoid activation function
def sigmoid(z):
    z = np.clip(z, -500, 500)
    return 1 / (1 + np.exp(-z))

# 4. Binary cross-entropy loss
def binary_cross_entropy(y, y_pred):
    epsilon = 1e-9

    loss = -np.mean(
        y * np.log(y_pred + epsilon)
        + (1 - y) * np.log(1 - y_pred + epsilon)
    )

    return loss

# 5. Display initial parameters
print("INITIAL WEIGHTS AND BIASES")
print("W1:\n", W1)
print("b1:\n", b1)
print("W2:\n", W2)
print("b2:\n", b2)

loss_history = []

# 6. Training loop
for epoch in range(epochs):

    # FORWARD PROPAGATION

    Z1 = np.dot(X, W1) + b1
    A1 = sigmoid(Z1)

    Z2 = np.dot(A1, W2) + b2
    A2 = sigmoid(Z2)

    # LOSS CALCULATION

    loss = binary_cross_entropy(y, A2)
    loss_history.append(loss)

    # BACKPROPAGATION

    # Output layer gradients
    dZ2 = (A2 - y) / n

    dW2 = np.dot(A1.T, dZ2)
    db2 = np.sum(dZ2, axis=0, keepdims=True)

    # Hidden layer gradients
    dA1 = np.dot(dZ2, W2.T)

    dZ1 = dA1 * A1 * (1 - A1)

    dW1 = np.dot(X.T, dZ1)
    db1 = np.sum(dZ1, axis=0, keepdims=True)

    # WEIGHT AND BIAS UPDATES

    W1 = W1 - learning_rate * dW1
    b1 = b1 - learning_rate * db1

    W2 = W2 - learning_rate * dW2
    b2 = b2 - learning_rate * db2

    # Display selected training stages
    if epoch in [0, 9, 99, 499, 999, 2499, 4999]:

        print("\nEpoch:", epoch + 1)
        print("Loss:", round(loss, 6))

        if epoch == 0:
            print("\nGradients in the first update")
            print("dW1:\n", dW1)
            print("db1:\n", db1)
            print("dW2:\n", dW2)
            print("db2:\n", db2)

            print("\nUpdated parameters after first iteration")
            print("W1:\n", W1)
            print("b1:\n", b1)
            print("W2:\n", W2)
            print("b2:\n", b2)

# 7. Final predictions
print("\nFINAL PREDICTIONS")

predictions = (A2 >= 0.5).astype(int)

for i in range(n):
    print(
        "Observation:", i + 1,
        "| Actual:", int(y[i, 0]),
        "| Probability:", round(A2[i, 0], 4),
        "| Predicted:", int(predictions[i, 0])
    )

# 8. Display initial and final loss
print("\nInitial loss:", round(loss_history[0], 6))
print("Final loss:", round(loss_history[-1], 6))
```

### 9.10.3 Understanding the Python implementation

The code is divided into four important operations.

**A. Forward propagation**

```python
Z1 = np.dot(X, W1) + b1
A1 = sigmoid(Z1)

Z2 = np.dot(A1, W2) + b2
A2 = sigmoid(Z2)
```

The input data is multiplied by the weights of the hidden layer. The hidden-layer activation function is applied. The resulting values are then passed to the output layer to calculate the final predictions.

**B. Loss calculation**

```python
loss = binary_cross_entropy(y, A2)
```

The predicted probabilities are compared with the actual class labels using binary cross-entropy.

**C. Backpropagation**

```python
dZ2 = (A2 - y) / n

dW2 = np.dot(A1.T, dZ2)
db2 = np.sum(dZ2, axis=0, keepdims=True)

dA1 = np.dot(dZ2, W2.T)
dZ1 = dA1 * A1 * (1 - A1)

dW1 = np.dot(X.T, dZ1)
db1 = np.sum(dZ1, axis=0, keepdims=True)
```

These statements calculate the gradients of the loss with respect to the weights and biases. The gradients are calculated first for the output layer and then propagated backwards to the hidden layer.

**D. Weight and bias updates**

```python
W1 = W1 - learning_rate * dW1
b1 = b1 - learning_rate * db1

W2 = W2 - learning_rate * dW2
b2 = b2 - learning_rate * db2
```

The parameters are updated by subtracting the learning rate multiplied by the corresponding gradient.

This process is repeated for the specified number of epochs.

### 9.10.4 Observing the training results

Students should examine the printed output and identify the following:

1. Initial weights and biases.
2. Gradients calculated during the first iteration.
3. Updated weights and biases after the first iteration.
4. Loss values at different training stages.
5. Final predicted probabilities and class labels.

The loss is expected to decrease during successful training, although it need not decrease at every individual iteration.

### 9.10.5 Experiments for students

Modify the Python code and observe the effect of each change.

1. Change the learning rate from 1.0 to 0.1.
2. Change the learning rate from 1.0 to 2.0.
3. Change the number of epochs from 5,000 to 500.
4. Change the number of hidden neurons from 2 to 4. Update the weight and bias dimensions accordingly.
5. Remove the hidden layer and observe whether the network can learn the XOR relationship.

These experiments help students understand the importance of network architecture and training parameters.

---

## 9.11 Summary

An Artificial Neural Network is a machine learning model consisting of interconnected artificial neurons arranged in layers.

An artificial neuron calculates a weighted sum of its inputs, adds a bias and applies an activation function. A neural network without a hidden layer directly connects inputs to outputs, whereas a network with a hidden layer can learn nonlinear relationships.

Activation functions determine how neurons transform their weighted sums. Sigmoid is commonly used for binary classification output, softmax for mutually exclusive multiclass classification output, ReLU for hidden layers and linear activation for regression output.

Loss functions measure prediction error. Mean Squared Error is commonly used for regression, while binary cross-entropy and categorical cross-entropy are commonly used for classification.

An ANN learns through forward propagation, loss calculation, backpropagation and parameter updates. Backpropagation calculates gradients, while gradient descent uses those gradients to update weights and biases.

---

## 9.12 Review Questions

### A. Multiple-choice questions

1. The basic computational unit of an artificial neural network is called:

   A. Decision tree

   B. Artificial neuron

   C. Support vector

   D. Cluster

2. Which parameter determines the strength of an input's contribution to a neuron?

   A. Epoch

   B. Bias

   C. Weight

   D. Loss

3. Which activation function is commonly used in the output layer for binary classification?

   A. ReLU

   B. Sigmoid

   C. Linear

   D. Tanh

4. Which activation function is commonly used in the output layer for mutually exclusive multiclass classification?

   A. Softmax

   B. ReLU

   C. Linear

   D. Tanh

5. Which loss function is commonly used for regression?

   A. Binary cross-entropy

   B. Categorical cross-entropy

   C. Mean Squared Error

   D. Hinge loss

6. What is the primary purpose of backpropagation?

   A. Generate random observations

   B. Calculate gradients of the loss with respect to model parameters

   C. Split data into training and testing sets

   D. Normalize input variables

7. Which algorithm uses gradients to update weights in the direction that reduces the loss?

   A. K-means

   B. Decision tree

   C. Gradient descent

   D. Principal Component Analysis

8. One complete pass through the training dataset is called:

   A. Batch

   B. Epoch

   C. Feature

   D. Gradient

9. Which function is commonly used in hidden layers of feedforward neural networks?

   A. ReLU

   B. Softmax

   C. Binary cross-entropy

   D. Mean Squared Error

10. A network with two input neurons, three hidden neurons and one output neuron has which architecture?

    A. 2–1–3

    B. 3–2–1

    C. 2–3–1

    D. 1–2–3

### B. Short-answer questions

1. Define an artificial neural network.
2. Explain the roles of weights and bias in an artificial neuron.
3. What is an activation function? Why is it required?
4. Differentiate between a network with and without a hidden layer.
5. Explain the working of the sigmoid activation function.
6. Differentiate between sigmoid and softmax activation functions.
7. What is a loss function? Give two examples.
8. Explain forward propagation.
9. What is backpropagation?
10. Explain the role of the learning rate.

### C. Descriptive and numerical questions

1. Explain the architecture of an artificial neural network with a neat diagram.
2. Describe the working of an artificial neuron with a numerical example.
3. Explain the structure and mathematical operation of a neural network with one hidden layer.
4. Compare activation functions used in neural networks.
5. Explain the suitability of activation and loss functions for binary classification, multiclass classification and regression.
6. Describe the complete learning process of an ANN.
7. Explain how gradient descent updates the weights of a neural network.
8. A neuron receives two inputs $x_1=2$ and $x_2=3$, with weights $w_1=0.4$ and $w_2=0.5$, and bias $b=-0.2$. Calculate the weighted sum.
9. Explain the difference between an epoch and a batch.
10. Describe how backpropagation and gradient descent work together during neural network training.

### D. Programming exercises

1. Write a Python program using NumPy to calculate the weighted sum of an artificial neuron.
2. Write a Python function to implement the sigmoid activation function.
3. Calculate the output of a neuron for a given input, weights and bias.
4. Implement a simple neural network with one hidden layer using NumPy.
5. Modify the backpropagation program to use a different learning rate and compare the training loss.
