
<img src="https://github.com/user-attachments/assets/c954b5c6-8624-4e05-9c4a-91d90ce84d14" width=30% height=30%>

Here's the text with LaTeX formulas reformatted to be compatible with Obsidian's display:

"在Transformer模型中，位置编码（Positional Encoding）是为了让模型能够利用输入序列中每个元素的位置信息。因为Transformer模型本质上是无序的，它并不像RNN那样天然地保留序列信息，所以需要显式地引入位置信息。

### 位置编码的计算
图中展示了位置编码的计算方式：

$$PE(pos, 2i) = \sin\left(\frac{pos}{10000^{2i/d_{\text{model}}}}\right)$$

$$PE(pos, 2i+1) = \cos\left(\frac{pos}{10000^{2i/d_{\text{model}}}}\right)$$

其中：
- $pos$ 是位置（从0开始）。
- $i$ 表示维度的索引。
- $d_{\text{model}}$ 是嵌入向量的维度。

### 位置编码的作用
位置编码生成的向量与输入的 token 嵌入向量（Token Embeddings）相加，从而将位置信息注入到输入中。这个相加的过程可以看作是对输入的 token 添加了位置信息，使得模型能够识别每个 token 在序列中的位置。

### 解释图示
图示展示了如何将位置编码和 token 的嵌入向量相加：
1. **Token Embeddings**：每个 token 被转换成一个高维向量（比如512维），这些向量表示了 token 的语义信息。
2. **Positional Encoding**：每个位置生成一个相应的高维向量，这些向量表示了位置信息。
3. **Positional Input Embeddings**：将 token 的嵌入向量和位置编码向量相加，得到包含位置信息的输入嵌入向量。

### 具体步骤
1. **Token Embeddings**：首先，输入序列中的每个 token 会被转换成一个固定维度的向量。例如，假设输入序列为 ["我", "爱", "你"]，每个 token 会被映射到一个512维的向量。
2. **Positional Encoding**：为每个位置（时间步）生成一个位置编码向量。这个位置编码向量也是512维的，使用前述的公式计算。
3. **相加**：将每个 token 的嵌入向量与其对应位置的编码向量相加，得到包含位置信息的输入嵌入向量。

例如，对于第一个时间步：
- Token 嵌入向量为 $\mathbf{E_1}$。
- 位置编码向量为 $\mathbf{P_1}$。
- 最终的输入嵌入向量为 $\mathbf{E_1} + \mathbf{P_1}$。

通过这种方式，模型不仅能够获取 token 的语义信息，还能获取它们在序列中的位置信息，从而更好地处理序列数据。"

In this reformatted version:

1. Inline formulas now use single dollar signs ($...$) instead of \(...\).
2. Display equations use double dollar signs ($$...$$) instead of standalone equations.

These changes ensure that the LaTeX formulas will render correctly in Obsidian.