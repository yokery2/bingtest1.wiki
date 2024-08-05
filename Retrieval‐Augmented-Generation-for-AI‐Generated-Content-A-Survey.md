# 人工智能生成内容的检索增强生成：一项调查
 (https://arxiv.org/pdf/2402.19473.pdf)  （2402.19473）
 

于 2024 年 2 月 29 日在 cs.CV上发表 ，作者：[Penghao Zhao](https://www.emergentmind.com/search?q=Penghao+Zhao)、[Hailin Zhang](https://www.emergentmind.com/search?q=Hailin+Zhang)、[Qinhan Yu](https://www.emergentmind.com/search?q=Qinhan+Yu)、[Zhengren Wang](https://www.emergentmind.com/search?q=Zhengren+Wang)、[Yunteng Geng](https://www.emergentmind.com/search?q=Yunteng+Geng)、[Fang Cheng Fu](https://www.emergentmind.com/search?q=Fangcheng+Fu)、[Ling Yang](https://www.emergentmind.com/search?q=Ling+Yang)、[Wentao Zhang](https://www.emergentmind.com/search?q=Wentao+Zhang)、[Bin Cui](https://www.emergentmind.com/search?q=Bin+Cui)和[Jie Jiang](https://www.emergentmind.com/search?q=Jie+Jiang)。

### 抽象的

模型算法的进步、基础模型的增长以及高质量数据集的获取推动了[人工智能](https://www.emergentmind.com/search?q=Artificial+Intelligence&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2402.19473)生成内容 ( [AIGC](https://www.emergentmind.com/search?q=AIGC&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2402.19473) ) 的发展。尽管取得了显著的成功，但 AIGC 仍然面临着诸如更新知识、处理长尾数据、减少数据泄露以及管理高昂的[训练和推理](https://www.emergentmind.com/search?q=Training+And+Inference&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2402.19473)成本等障碍。[检索增强生成](https://www.emergentmind.com/search?q=Retrieval-augmented+Generation&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2402.19473)( [RAG](https://www.emergentmind.com/search?q=RAG&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2402.19473) ) 最近成为解决此类挑战的[范例](https://www.emergentmind.com/search?q=Paradigm&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2402.19473)。具体而言，RAG 引入了[信息检索](https://www.emergentmind.com/search?q=Information+Retrieval&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2402.19473)过程，通过从可用数据存储中检索相关对象来增强生成过程，从而提高准确性和增强鲁棒性。在本文中，我们全面[回顾了](https://www.emergentmind.com/search?q=Review&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2402.19473)将 RAG 技术集成到 AIGC 场景中的现有努力。我们首先根据[检索器](https://www.emergentmind.com/search?q=Retriever&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2402.19473)如何增强生成器对 RAG 基础进行分类，提炼出各种[检索器和生成器的](https://www.emergentmind.com/search?q=Retrievers&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2402.19473)[增强](https://www.emergentmind.com/search?q=Augmentation&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2402.19473)[方法](https://www.emergentmind.com/search?q=Methodologies&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2402.19473)的基本[抽象](https://www.emergentmind.com/search?q=Abstractions&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2402.19473)。这种统一的视角涵盖了所有 RAG 场景，阐明了有助于未来潜在进步的进步和关键技术。我们还总结了 RAG 的其他增强方法，以促进[RAG 系统](https://www.emergentmind.com/search?q=RAG+Systems&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2402.19473)的有效设计和实施。然后从另一个角度，我们调查了 RAG 在不同[模式](https://www.emergentmind.com/search?q=Modalities&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2402.19473)和任务中的实际应用，为研究人员和从业者提供了有价值的参考。此外，我们介绍了 RAG 的基准，讨论了当前 RAG 系统的局限性，并提出了未来研究的潜在方向。Github：[https://github.com/PKU-DAIR/RAG-Survey](https://github.com/PKU-DAIR/RAG-Survey)。[](https://www.emergentmind.com/search?q=Augmentation&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2402.19473)[](https://www.emergentmind.com/search?q=Methodologies&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2402.19473)[](https://www.emergentmind.com/search?q=Retrievers&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2402.19473)[](https://www.emergentmind.com/search?q=RAG+Systems&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2402.19473)[](https://www.emergentmind.com/search?q=Modalities&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2402.19473)[](https://github.com/PKU-DAIR/RAG-Survey)

![](https://cdn.filestackcontent.com/resize=w:800,fit:max/auto_image/compress/hZdxmmWJTvWPAQSvxDQh)

RAG 架构处理用户查询以从相关数据源检索并生成多模式结果。

### 概述

- 这篇综述论文对检索增强生成 (RAG) 进行了详尽的概述，这是一种通过整合外部信息来改进 AI 生成内容的技术。
    
- 它将 RAG 方法分为四种范式：基于查询、基于潜在表示、基于逻辑和推测 RAG，每种范式都旨在通过不同的方式提高生成质量。
    
- 本文讨论了 RAG 的增强功能，重点关注输入、检索器、生成器、结果和整个 RAG 管道，以提高效率和效力。
    
- 它研究了 RAG 在不同领域的广泛应用，并强调了 RAG 当前的局限性和未来发展的方向。
    

## 人工智能生成内容的检索增强生成综合调查

### 检索增强生成 (RAG) 简介

[在人工智能](https://www.emergentmind.com/search?q=Artificial+Intelligence&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)生成内容 ( [AIGC](https://www.emergentmind.com/search?q=AIGC&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473) )领域，[检索增强生成](https://www.emergentmind.com/search?q=Retrieval-augmented+Generation&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)( [RAG](https://www.emergentmind.com/search?q=RAG&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473) ) 已成为一个关键范式，旨在通过[检索机制整合相关外部信息来提高](https://www.emergentmind.com/search?q=Retrieval&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)[生成模型的性能。尽管 RAG 对各种](https://www.emergentmind.com/search?q=Generative+Models&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)[模式](https://www.emergentmind.com/search?q=Modalities&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)和任务产生了重大影响，但对 RAG 的基础策略、增强功能、应用和基准的[整体](https://www.emergentmind.com/search?q=Holistic&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)[回顾](https://www.emergentmind.com/search?q=Review&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)却明显缺失。本综述旨在通过提供 RAG 开发的详尽概述来弥补这一空白，强调其[方法](https://www.emergentmind.com/search?q=Methodologies&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)、增强功能、多样化应用和潜在的未来方向。旨在提高[](https://www.emergentmind.com/search?q=Generative+Models&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)[](https://www.emergentmind.com/search?q=Retrieval&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)尽管它对各个领域都产生了重大影响[](https://www.emergentmind.com/search?q=Modalities&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)[](https://www.emergentmind.com/search?q=Holistic&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473) [](https://www.emergentmind.com/search?q=Review&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)本调查旨在通过提供 RAG 发展的详尽概述来弥补这一差距，强调其[](https://www.emergentmind.com/search?q=Methodologies&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)

### RAG 中的方法

根据[信息检索](https://www.emergentmind.com/search?q=Information+Retrieval&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)过程如何增强生成，RAG 方法大致可分为四个主要[范式：](https://www.emergentmind.com/search?q=Paradigms&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)[](https://www.emergentmind.com/search?q=Information+Retrieval&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)

- **[基于查询](https://www.emergentmind.com/search?q=Query&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)的 RAG**：通常称为[提示](https://www.emergentmind.com/search?q=Prompt&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473) [增强](https://www.emergentmind.com/search?q=Augmentation&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)，其中检索到的信息直接集成到生成输入的初始阶段。
- **[基于潜在](https://www.emergentmind.com/search?q=Latent&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)表示的 RAG ：以生成模型和检索对象的**[潜在表示](https://www.emergentmind.com/search?q=Latent+Representations&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)之间的交互为中心，以提高生成过程中的内容质量。[](https://www.emergentmind.com/search?q=Latent+Representations&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)
- **[基于Logit](https://www.emergentmind.com/search?q=Logit&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)的 RAG** ：专注于在生成序列期间在 logit（最终[softmax函数的输入）级别组合来自检索过程的信息。](https://www.emergentmind.com/search?q=Softmax&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)
- **推测性 RAG**：利用检索来潜在地替代某些生成步骤，旨在节省资源并提高响应速度。

### RAG 中的增强功能

RAG 的增强功能旨在提高 RAG[管道](https://www.emergentmind.com/search?q=Pipeline&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)的效率和有效性，其中包括：

- **输入增强：查询**[转换](https://www.emergentmind.com/search?q=Transformation&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)和[数据增强](https://www.emergentmind.com/search?q=Data+Augmentation&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)等技术，用于细化初始输入以获得更好的检索结果。
- **[检索器](https://www.emergentmind.com/search?q=Retriever&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)增强：**[采用递归](https://www.emergentmind.com/search?q=Recursive&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)检索、块优化和[微调](https://www.emergentmind.com/search?q=Finetuning&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)检索器等策略检索内容的质量和[相关性。](https://www.emergentmind.com/search?q=Relevance&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)
- **[发电机](https://www.emergentmind.com/search?q=Generator&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)增强：结合**[快速工程](https://www.emergentmind.com/search?q=Prompt+Engineering&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)和[解码调整](https://www.emergentmind.com/search?q=Decoding+Tuning&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)等方法来增强发电机产生高质量输出的能力。
- **结果增强**：重写输出等技术可确保最终生成的内容更加准确、符合事实。
- **RAG 管道增强**：旨在优化整个 RAG 管道的方法，包括[自适应检索](https://www.emergentmind.com/search?q=Adaptive+Retrieval&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)和[迭代](https://www.emergentmind.com/search?q=Iterative&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)RAG，以实现高效处理和改进结果。

### RAG 的应用

RAG 的[适应性](https://www.emergentmind.com/search?q=Adaptability&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)使其适用于广泛的领域和任务，包括但不限于文本、代码、音频、图像、视频、[3D 内容](https://www.emergentmind.com/search?q=3D+Content&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)生成和知识整合。这些应用中的每一个都展示了 RAG 能够通过利用实时检索到的其他外部信息来显著提高内容相关性、​​准确性和整体质量的能力。

### 基准和当前限制

[RAG 系统通过多个基准进行评估，这些基准衡量了噪声鲁棒性、负面拒绝和](https://www.emergentmind.com/search?q=RAG+Systems&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)[信息集成](https://www.emergentmind.com/search?q=Information+Integration&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)等方面。各种限制仍然[带来](https://www.emergentmind.com/search?q=Pose&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)挑战，包括检索结果中的噪声、额外开销以及检索和生成组件之间交互的复杂性。此外，与[长上下文](https://www.emergentmind.com/search?q=Long+Context&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)生成相关的[限制](https://www.emergentmind.com/search?q=Restrictions&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)带来了需要解决的其他障碍。[](https://www.emergentmind.com/search?q=Long+Context&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2402.19473)

### 未来发展方向

RAG 的未来发展可以集中在更先进的研究方法、高效的部署和处理、结合长尾和实时知识，以及将 RAG 与其他技术相结合以进一步增强生成模型。

### 结论

随着 RAG 的不断发展，其在提升 AIGC 质量方面的能力是不可否认的。通过解决当前的局限性并探索新的增强功能和应用，RAG 将在众多领域为 AIGC 的进步做出重大贡献，标志着智能生成模型开发的一个激动人心的阶段。