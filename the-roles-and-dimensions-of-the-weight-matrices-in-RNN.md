Here's the text with LaTeX formulas formatted to be compatible with Obsidian's display:

Let's clarify the roles and dimensions of the weight matrices $W_h$ and $W_x$ in the context of a recurrent neural network (RNN).

### Recurrent Neural Network (RNN) Overview
An RNN processes sequences of data one step at a time, maintaining a hidden state that captures information from previous steps. The hidden state at time step $t$ is updated based on the current input and the hidden state from the previous time step.

### Hidden State Update Equation
The hidden state update equation is typically written as:
$$ h_t = \sigma(W_h h_{t-1} + W_x x_t + b) $$

Let's break down each component:
1. **$h_t$**: The hidden state at time step $t$.
2. **$\sigma$**: A non-linear activation function (e.g., tanh or ReLU).
3. **$W_h$**: The weight matrix for the hidden state.
4. **$W_x$**: The weight matrix for the input.
5. **$h_{t-1}$**: The hidden state from the previous time step.
6. **$x_t$**: The input vector at time step $t$.
7. **$b$**: The bias vector.

### Dimensions of the Matrices and Vectors
1. **Hidden State ($h_t$)**:
   - The hidden state is a $d$-dimensional vector.
   - $h_t \in \mathbb{R}^d$.
2. **Input Vector ($x_t$)**:
   - The input vector is also typically a $d$-dimensional vector.
   - $x_t \in \mathbb{R}^d$.
3. **Weight Matrix for Hidden State ($W_h$)**:
   - $W_h$ is a weight matrix that transforms the previous hidden state $h_{t-1}$ to contribute to the new hidden state $h_t$.
   - Since $h_{t-1} \in \mathbb{R}^d$ and $h_t \in \mathbb{R}^d$, $W_h$ must be a $d \times d$ matrix.
   - $W_h \in \mathbb{R}^{d \times d}$.
4. **Weight Matrix for Input ($W_x$)**:
   - $W_x$ is a weight matrix that transforms the input vector $x_t$ to contribute to the new hidden state $h_t$.
   - Since $x_t \in \mathbb{R}^d$ and $h_t \in \mathbb{R}^d$, $W_x$ must also be a $d \times d$ matrix.
   - $W_x \in \mathbb{R}^{d \times d}$.
5. **Bias Vector ($b$)**:
   - The bias vector is added to the weighted sum of the hidden state and input to shift the activation function.
   - $b \in \mathbb{R}^d$.

### Hidden State Update in Detail
The hidden state update equation can be understood step-by-step as follows:
1. **Previous Hidden State Contribution**:
   - The previous hidden state $h_{t-1}$ is multiplied by the weight matrix $W_h$:
     $$W_h h_{t-1}$$
   - This operation has a complexity of $O(d^2)$ because $W_h$ is a $d \times d$ matrix and $h_{t-1}$ is a $d$-dimensional vector.
2. **Current Input Contribution**:
   - The current input $x_t$ is multiplied by the weight matrix $W_x$:
     $$ W_x x_t$$
   - This operation also has a complexity of $O(d^2)$ because $W_x$ is a $d \times d$ matrix and $x_t$ is a $d$-dimensional vector.
3. **Summation and Bias Addition**:
   - The results of the two matrix multiplications are summed, and the bias vector $b$ is added:
     $$W_h h_{t-1} + W_x x_t + b$$
4. **Activation Function**:
   - The non-linear activation function $\sigma$ is applied to the sum to produce the new hidden state $h_t$:
     $$h_t = \sigma(W_h h_{t-1} + W_x x_t + b)$$

### Complexity Analysis
- **Single Time Step**: The complexity of updating the hidden state at a single time step is dominated by the two matrix multiplications, each of which has a complexity of $O(d^2)$.
- **Entire Sequence**: For a sequence of $n$ time steps, the total complexity is $O(n \cdot d^2)$.

This explains why the computational complexity of a recurrent layer is $O(n \cdot d^2)$. The hidden state update involves matrix multiplications with $d \times d$ matrices, and this operation is repeated for all $n$ time steps in the sequence.