The paragraph describes the evolution of various AI models, including Markov fields, RNNs (Recurrent Neural Networks), and CNNs (Convolutional Neural Networks), and introduces the concept of attention. Here's an explanation of how the notion of attention was added to RNNs and CNNs:

### Attention Mechanism

The attention mechanism is a technique that allows models to focus on different parts of the input sequence when making predictions. This is particularly useful in tasks where the model needs to consider multiple elements of the input rather than just the most recent one.

### How Attention Was Added to RNNs

1. **Traditional RNNs**:
   - In traditional RNNs, the model processes the sequence element by element, and each state \( S_n \) depends on the previous state \( S_{n-1} \). This means that the model's focus is primarily on the most recent elements of the sequence.

2. **Incorporating Attention**:
   - The attention mechanism was introduced to allow the RNN to "peek" at other tokens in the sequence, not just the last one.
   - This means that at each step, the model can weigh the importance of different parts of the input sequence and use this information to make more informed predictions.
   - This is particularly useful in tasks like machine translation, where the context provided by various parts of the input sentence can be crucial for generating accurate translations.

### How Attention Was Added to CNNs

1. **Traditional CNNs**:
   - CNNs are typically used for tasks like image recognition, where they apply convolutional filters to capture spatial hierarchies in the data.
   - In sequence-based tasks, CNNs can also be used to capture local dependencies in the data.

2. **Incorporating Attention**:
   - The attention mechanism was added to CNNs to enhance their ability to focus on relevant parts of the input.
   - In the context of images, attention can help the model focus on specific regions that are more important for the task at hand.
   - In sequence-based tasks, attention allows the CNN to weigh different parts of the sequence, improving its ability to capture long-range dependencies and context.

### Summary

The introduction of the attention mechanism significantly enhanced the capabilities of RNNs and CNNs. By allowing these models to focus on different parts of the input sequence or data, attention helps them capture more relevant information and make better predictions. This innovation has been a key factor in the development of more advanced models, such as the Transformer, which relies heavily on attention mechanisms.