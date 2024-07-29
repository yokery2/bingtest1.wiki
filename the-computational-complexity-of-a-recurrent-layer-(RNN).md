Here's the text with LaTeX formulas formatted to be compatible with Obsidian's display:

To understand why the computational complexity of a recurrent layer is $O(n \cdot d^2)$, we need to delve into the operations performed by recurrent neural networks (RNNs) and how they process sequences of data. 

### Recurrent Neural Networks (RNNs)
RNNs process sequences of data one element at a time, maintaining a hidden state that captures information from previous elements in the sequence. Let's break down the operations involved:

1. **Input Representation**:
   - Each word (token) in the sequence is represented as a $d$-dimensional vector.
   - For a sequence of $n$ words, the input can be represented as a matrix $X \in \mathbb{R}^{n \times d}$.

2. **Hidden State Update**:
   - At each time step $t$, the RNN updates its hidden state $h_t$ based on the current input $x_t$ and the previous hidden state $h_{t-1}$.
   - The update rule typically involves a linear transformation followed by a non-linear activation function:
     $$
     h_t = \sigma(W_h h_{t-1} + W_x x_t + b)
     $$
   - Here, $W_h \in \mathbb{R}^{d \times d}$ is the weight matrix for the hidden state, $W_x \in \mathbb{R}^{d \times d}$ is the weight matrix for the input, $b \in \mathbb{R}^d$ is the bias vector, and $\sigma$ is a non-linear activation function (e.g., tanh or ReLU).

### Complexity Analysis

1. **Matrix Multiplications**:
   - The hidden state update involves two matrix multiplications: $W_h h_{t-1}$ and $W_x x_t$.
   - Each matrix multiplication $W_h h_{t-1}$ and $W_x x_t$ has a computational complexity of $O(d^2)$ because both $W_h$ and $W_x$ are $d \times d$ matrices and $h_{t-1}$ and $x_t$ are $d$-dimensional vectors.

2. **Hidden State Update for Each Time Step**:
   - The hidden state update is performed for each of the $n$ time steps in the sequence.
   - Therefore, the total computational complexity for updating the hidden state across all time steps is $O(n \cdot d^2)$.

### Summary
- **Single Time Step**: The complexity of updating the hidden state at a single time step is $O(d^2)$.
- **Entire Sequence**: The complexity of processing the entire sequence of $n$ words is $O(n \cdot d^2)$.

The reason for the $O(n \cdot d^2)$ complexity is that at each time step, the RNN performs matrix multiplications involving $d \times d$ matrices, and this operation is repeated for all $n$ time steps in the sequence.