
<img src="[assets/images/example-image.png](https://github.com/yokery2/bingtest1/blob/main/assets/images/iShot_2024-07-14_01.46.08.png)" alt="transform model" style="width:50%;" />
## Example Scenario

Suppose we have the following intermediate outputs and inputs at a particular sub-layer in the decoder:

- **Input to the sub-layer**: $x$
- **Output of the sub-layer**: $\text{SubLayer}(x)$
- **Layer normalization function**: $\text{LayerNorm}(\cdot)$

## Steps in "Add & Norm"

1. **Sub-layer Operation**: The input $x$ is passed through a sub-layer (e.g., Multi-Head Attention or Feed Forward Network), resulting in an output:

$$
\text{SubLayerOutput} = \text{SubLayer}(x)
$$

2. **Add (Residual Connection)**: The original input $x$ is added to the sub-layer output. This is the residual connection:

$$
\text{AddOutput} = x + \text{SubLayerOutput}
$$

3. **Normalization**: The result of the addition is then normalized using layer normalization:

$$
\text{NormOutput} = \text{LayerNorm}(\text{AddOutput})
$$

## Example in a Decoder Block

Let’s assume we are focusing on the "Encoder-Decoder Attention" sub-layer in the decoder.

### Inputs and Outputs

- **Input to the Encoder-Decoder Attention sub-layer**: $x$
- **Output of the Encoder-Decoder Attention sub-layer**: $\text{AttentionOutput}$

### Applying "Add & Norm"

1. **Sub-layer Operation**:

$$
\text{AttentionOutput} = \text{EncoderDecoderAttention}(x)
$$

2. **Add (Residual Connection)**:

$$
\text{AddOutput} = x + \text{AttentionOutput}
$$

3. **Normalization**:

$$
\text{NormOutput} = \text{LayerNorm}(\text{AddOutput})
$$

### Putting It All Together

Let's say the input $x$ is a vector $[1.0, 2.0, 3.0]$ and the sub-layer output $\text{AttentionOutput}$ is $[0.5, 0.5, 0.5]$.

1. **Sub-layer Operation**:

$$
\text{AttentionOutput} = [0.5, 0.5, 0.5]
$$

2. **Add (Residual Connection)**:

$$
\text{AddOutput} = [1.0, 2.0, 3.0] + [0.5, 0.5, 0.5] = [1.5, 2.5, 3.5]
$$

3. **Normalization**:

$$
\text{NormOutput} = \text{LayerNorm}([1.5, 2.5, 3.5])
$$

Assuming LayerNorm scales and shifts the values appropriately, the final normalized output would be a vector with values adjusted to have a mean of 0 and a variance of 1.

## Conclusion

The "Add & Norm" operation helps maintain the flow of information and stabilizes the training process by ensuring that the gradients do not vanish or explode. This operation is crucial for the effective functioning of deep transformer models.