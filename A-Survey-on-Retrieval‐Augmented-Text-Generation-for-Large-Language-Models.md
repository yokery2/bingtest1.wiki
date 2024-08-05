
# [ 大型语言模型的检索增强文本生成调查](https://arxiv.org/pdf/2404.10981.pdf)  (2404.10981)

由[Yizheng Huang](https://www.emergentmind.com/search?q=Yizheng+Huang)和[Jimmy Huang](https://www.emergentmind.com/search?q=Jimmy+Huang) 于 2024 年 4 月 17 日在cs.IR 、 cs.AI 和cs.CL 上发布 。[](https://www.emergentmind.com/search?q=Yizheng+Huang)[](https://www.emergentmind.com/search?q=Jimmy+Huang)

### 抽象的

[检索增强生成](https://www.emergentmind.com/search?q=Retrieval-augmented+Generation&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2404.10981)( [RAG](https://www.emergentmind.com/search?q=RAG&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2404.10981) ) 将[检索](https://www.emergentmind.com/search?q=Retrieval&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2404.10981)方法与深度学习的进步相结合，通过动态集成最新的外部信息来解决[LLM的静态限制。该方法主要侧重于文本领域，为 LLM 生成合理但不正确的响应提供了一种](https://www.emergentmind.com/search?q=LLMs&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2404.10981)[经济有效的](https://www.emergentmind.com/search?q=Cost-effective&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2404.10981)解决方案，从而通过使用真实世界数据提高了其输出的准确性和[可靠性](https://www.emergentmind.com/search?q=Reliability&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2404.10981)。由于 RAG 的复杂性日益增加并包含了可能影响其性能的多种概念，本文将 RAG[范式分为四类：预检索、检索、后检索和生成，从检索的角度提供了详细的视角。](https://www.emergentmind.com/search?q=Paradigm&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2404.10981)[它概述](https://www.emergentmind.com/search?q=Real-World+Data&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2404.10981)了 RAG 的发展，并通过分析重要研究讨论了该领域的进展。此外，本文还介绍了 RAG 的评估方法，解决了所面临的挑战并提出了未来的研究方向。通过提供有组织的框架和分类，该研究旨在巩固对 RAG 的现有研究，阐明其技术基础，并强调其拓宽LLM 的[适应性和应用的潜力。](https://www.emergentmind.com/search?q=Adaptability&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2404.10981)[](https://www.emergentmind.com/search?q=Paradigm&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2404.10981)[](https://www.emergentmind.com/search?q=Adaptability&utm_campaign=paper&utm_medium=web&utm_content=abstract&utm_term=%2Fpapers%2F2404.10981)

![](https://cdn.filestackcontent.com/resize=w:800,fit:max/auto_image/compress/gwbjJLKXS6uMSncTXmeC)

标题描绘了一个统一的 RAG 框架，详细说明了其基本工作流程和范例。

### 概述

- 本文深入探讨了检索增强生成 (RAG) 及其在解决 LLM 局限性方面的应用，通过结合最新的外部数据来提高响应准确性。
    
- 它引入了一个结构化的四阶段 RAG 实施框架，其中包括预检索、检索、后检索和生成阶段，强调了每个阶段在增强基于文本的 AI 系统中的作用。
    
- RAG 系统的评估包括分段分析和端到端评估等方法，确保对各个组件和整体系统性能进行全面评估。
    
- 未来前景表明，RAG 应用将扩展到多模态数据，检索方法的进步将增强 LLM 的适应性和精确度。
    

## 研究检索增强生成 (RAG) 的演进和机制以增强 LLM

### 介绍

本文探讨了[检索增强生成](https://www.emergentmind.com/search?q=Retrieval-augmented+Generation&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)( [RAG](https://www.emergentmind.com/search?q=RAG&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981) )的进展和[方法](https://www.emergentmind.com/search?q=Methodologies&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)，重点介绍了其在克服[LLM](https://www.emergentmind.com/search?q=LLMs&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)因[静态训练数据](https://www.emergentmind.com/search?q=Static+Training+Datasets&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)集而受到的局限性方面的作用。通过整合动态、最新的外部信息，RAG 解决了 LLM 中的响应准确性问题，例如在专业领域的表现不佳以及对看似合理但不正确的答案的“幻觉”。分析涵盖了检索前[、](https://www.emergentmind.com/search?q=Retrieval&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)检索、检索后和生成阶段，为 RAG 在基于文本的 AI 系统中的应用提供了全面的框架，并深入了解了[多模态应用](https://www.emergentmind.com/search?q=Multimodal+Applications&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)。[](https://www.emergentmind.com/search?q=Retrieval-augmented+Generation&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)[](https://www.emergentmind.com/search?q=RAG&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)[](https://www.emergentmind.com/search?q=LLMs&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)[](https://www.emergentmind.com/search?q=Static+Training+Datasets&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)[](https://www.emergentmind.com/search?q=Retrieval&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)[](https://www.emergentmind.com/search?q=Multimodal+Applications&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)

### RAG实施框架

RAG实施的四个阶段结构包括：

- **预检索：**[索引](https://www.emergentmind.com/search?q=Indexing&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)和[查询](https://www.emergentmind.com/search?q=Query&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981) [操作](https://www.emergentmind.com/search?q=Manipulation&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)等操作为系统进行高效的[信息检索](https://www.emergentmind.com/search?q=Information+Retrieval&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)做好准备。
- **检索：**此阶段采用方法搜索和排序与输入查询相关的数据，利用[BM25等传统技术和](https://www.emergentmind.com/search?q=BM25&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)[BERT](https://www.emergentmind.com/search?q=BERT&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)等较新的面向语义的模型。
- **后检索：**涉及[重新排序](https://www.emergentmind.com/search?q=Re-ranking&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)和[过滤](https://www.emergentmind.com/search?q=Filtering&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)，以优化生成阶段检索内容的选择。
- **生成：**生成最终的文本输出，将检索到的信息与原始查询合并以产生准确且符合上下文的响应。

### RAG 系统评估

本文讨论了以下方面的评估方法：

- **分段分析：**单独检查检索和生成组件，以准确评估相关任务（例如[问答）](https://www.emergentmind.com/search?q=Question+Answering&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)中的表现。
- **端到端评估：**评估系统的整体性能，以确保生成的响应的[一致性](https://www.emergentmind.com/search?q=Coherence&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)和[正确性](https://www.emergentmind.com/search?q=Correctness&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)。

### 影响和理论意义

法学硕士 (LLM) 中的检索机制的整合具有实际和[理论意义](https://www.emergentmind.com/search?q=Theoretical+Implications&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)：

- **实际应用：**通过整合实时数据增强LLM 在各个领域的[适应性](https://www.emergentmind.com/search?q=Adaptability&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)，从而保持其随时间的[相关性。](https://www.emergentmind.com/search?q=Relevance&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)
- **理论进步：** RAG[促使](https://www.emergentmind.com/search?q=Prompts&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)重新评估传统的[LLM](https://www.emergentmind.com/search?q=LLM&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)架构，提出了与外部数据源动态交互的[混合模型。](https://www.emergentmind.com/search?q=Hybrid+Models&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)

### 未来前景和发展

展望未来，该论文建议将 RAG 应用扩展到文本之外，以涵盖[多模态](https://www.emergentmind.com/search?q=Multimodal&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)数据，这可能会彻底改变[交互式人工智能和自动内容创建等领域。](https://www.emergentmind.com/search?q=Interactive&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)[可微分搜索索引](https://www.emergentmind.com/search?q=Differentiable+Search+Indices&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)和生成模型集成等检索方法的进步有望进一步提高[RAG 系统](https://www.emergentmind.com/search?q=RAG+Systems&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)的精度和效率。

### 结论

本文对 RAG 方法进行了结构化检查和[分类](https://www.emergentmind.com/search?q=Categorization&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)，并从检索角度进行了详细分析。通过讨论 RAG 的演变、对其机制进行分类并强调其影响，本研究为旨在通过检索增强[技术](https://www.emergentmind.com/search?q=Retrieval-augmented&utm_campaign=paper&utm_medium=web&utm_content=summary&utm_term=%2Fpapers%2F2404.10981)推进 LLM 功能和应用的研究人员提供了重要资源。



