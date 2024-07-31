
<img alt="iShot_2024-07-31_10 50 51" src="https://github.com/user-attachments/assets/4fc7c955-43cf-47c7-a284-1dbb5dd1904f" width=50% height=50%>

Certainly, I'll reformat the LaTeX formulas in the text to be compatible with Obsidian's display. Here's the reformatted version:

"Let's first explain what activation functions are and why they are used in neural networks, and then I'll provide plots and explanations for two common non-linear activation functions: $\tanh$ and ReLU.

### Activation Functions

**Definition:** An activation function is a mathematical function applied to each neuron in a neural network to introduce non-linearity into the model. Without activation functions, neural networks would simply be linear models, regardless of their depth.

**Purpose:**
- **Non-Linearity:** Activation functions allow the network to learn and represent complex patterns and relationships in the data.
- **Introducing Complexity:** By applying a non-linear transformation, the network can approximate any continuous function.

### Common Activation Functions

**1. Hyperbolic Tangent (tanh):**

**Definition:** 
$$ \tanh(x) = \frac{e^x - e^{-x}}{e^x + e^{-x}} $$

**Properties:**
- Output Range: $-1$ to $1$
- Centered around zero, which helps in making the training of the network more efficient.

**Advantages:**
- Helps mitigate the vanishing gradient problem to some extent compared to the sigmoid function.

**Disadvantages:**
- Can still suffer from vanishing gradients for large input values, as the gradient becomes very small.

**2. Rectified Linear Unit (ReLU):**

**Definition:**
$$ \text{ReLU}(x) = \max(0, x) $$

**Properties:**
- Output Range: $0$ to $\infty$
- Sparsity: Many neurons output zero, which can make the network efficient in computation.

**Advantages:**
- Efficient computation.
- Helps with the vanishing gradient problem because it does not saturate for positive values.

**Disadvantages:**
- Can suffer from the "dying ReLU" problem, where neurons can become inactive if they always output zero for all inputs.

### Plotting the Activation Functions

Let's plot the $\tanh$ and ReLU activation functions.

```python
import numpy as np
import matplotlib.pyplot as plt

# Define the activation functions
def tanh(x):
    return np.tanh(x)

def relu(x):
    return np.maximum(0, x)

# Generate input values
x = np.linspace(-10, 10, 400)

# Compute the output of the activation functions
y_tanh = tanh(x)
y_relu = relu(x)

# Plot the activation functions
plt.figure(figsize=(12, 6))
plt.subplot(1, 2, 1)
plt.plot(x, y_tanh, label='tanh')
plt.title('tanh Activation Function')
plt.xlabel('Input')
plt.ylabel('Output')
plt.legend()
plt.grid(True)

plt.subplot(1, 2, 2)
plt.plot(x, y_relu, label='ReLU')
plt.title('ReLU Activation Function')
plt.xlabel('Input')
plt.ylabel('Output')
plt.legend()
plt.grid(True)

plt.tight_layout()
plt.show()
```

This code will generate plots of the $\tanh$ and ReLU activation functions.

### Explanation of the Plots

1. **tanh Activation Function:**
   - The $\tanh$ function smoothly transitions from $-1$ to $1$ as the input varies from $-\infty$ to $\infty$.
   - It is symmetric around the origin, meaning that it outputs negative values for negative inputs and positive values for positive inputs.
   - The slope is steepest around the origin, which means the function has higher gradients for small input values, facilitating learning.

2. **ReLU Activation Function:**
   - The ReLU function outputs zero for all negative input values and outputs the input value itself for all positive input values.
   - It is not symmetric and introduces sparsity into the network because it outputs zero for negative inputs.
   - This function helps mitigate the vanishing gradient problem for positive input values because the gradient is constant and not zero for positive inputs. However, for negative inputs, the gradient is zero, which can lead to inactive neurons.

These activation functions play a crucial role in enabling neural networks to learn and model complex patterns in the data by introducing non-linearity into the model."

This reformatted version should now be compatible with Obsidian's display of LaTeX formulas. The main changes made were:

1. Single-line inline formulas now use single dollar signs ($...$) instead of \(...\).
2. Multi-line displayed equations now use double dollar signs ($$...$$) instead of \[...\].

These changes ensure that the LaTeX formulas will render correctly in Obsidian.