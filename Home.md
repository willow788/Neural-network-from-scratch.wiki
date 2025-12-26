# 🏠 Home

## Neural Network From Scratch (NumPy • XOR Classifier)

This project implements a simple feed-forward neural network **from scratch using NumPy**. The network learns the XOR logic function and is built without using any deep-learning frameworks. It demonstrates the key ideas behind neural networks:

* Forward propagation
* Activation functions
* Loss calculation
* Backpropagation
* Gradient descent

This repository is intended as an educational resource for learning and experimentation.

---

# 🚀 Getting Started

## Requirements

* Python 3.8+
* NumPy

Install NumPy:

```bash
pip install numpy
```

## Running the Project

```bash
python main.py
```

You should see the training loss decrease and predictions converge close to the expected XOR outputs.

---

# 🧠 Architecture

## Network Structure

The project implements a **single-hidden-layer neural network**:

* Input Layer: 2 neurons
* Hidden Layer: 4 neurons
* Output Layer: 1 neuron
* Activation Function: Sigmoid
* Loss Function: Mean Squared Error
* Optimizer: Gradient Descent

### Forward Pass

1. Inputs are multiplied with weights and added to biases.
2. Sigmoid activation is applied.
3. Output layer produces a prediction between 0 and 1.

### Backpropagation

Gradients are manually calculated using the chain rule.
Weights and biases are updated to reduce prediction error.

---

# 📚 Theory

## Why XOR?

The XOR function cannot be separated linearly. A hidden layer is required, making XOR a classic demonstration of why neural networks matter.

## Sigmoid Function

Maps values into the range **0 to 1**, useful for binary outputs.

Derivative:

```
f(x) * (1 − f(x))
```

## Loss Function

Mean Squared Error is used to measure how far predictions are from expected values.

## Gradient Descent

Weights are updated opposite to the gradient direction to minimize loss.

---

# 🔧 Training & Debugging

## Training Behaviour

At the beginning, predictions are random.
As training progresses, loss should decrease steadily.

If the model is not learning:

* Reduce or increase learning rate
* Ensure sigmoid derivative is correct
* Confirm gradients are applied to the correct weights
* Use small random weight initialization

## Expected Output

Predictions should converge near:

```
0
1
1
0
```

---

# ❓ FAQ

### Why build this from scratch?

To understand how deep-learning frameworks work internally.

### Why XOR?

Because it requires non-linear decision boundaries, making it a perfect neural-network demo.

### Can I extend this?

Yes. Possible next steps:

* Add more layers
* Try ReLU activation
* Implement different losses
* Train on other datasets

### Does this replace PyTorch or TensorFlow?

No. This is an educational implementation.


