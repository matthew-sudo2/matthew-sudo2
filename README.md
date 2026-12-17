# Matthew John Bote

*Machine Learning · Deep Learning · Large Language Models*

---

### About

Machine Learning researcher interested in neural network architectures, optimization, and language models. Focused on understanding research through mathematical foundations, implementation, and empirical experimentation.

Currently exploring LLM alignment, safety, pre-training, and post-training.

### Research Interests

- Deep Learning & Optimization
- Transformer Architectures & Attention
- LLM Pre-training & Post-training
- Alignment, Safety & Robustness
- Efficient Training & Inference

---

### A look inside a Transformer

The attention mechanism:

$$
\operatorname{Attention}(Q,K,V)
=
\operatorname{softmax}
\left(
\frac{QK^\top}{\sqrt{d_k}}
\right)V
$$

A simplified view of the forward pass:

```mermaid
flowchart TD
    A["Input Tokens"] --> B["Token Embeddings"]
    B --> C["Positional Information"]
    C --> D["Multi-Head Self-Attention"]
    D --> E["Residual Connection + LayerNorm"]
    E --> F["Feed-Forward Network"]
    F --> G["Residual Connection + LayerNorm"]
    G --> H["Output Representations"]
    H --> I["Linear Projection"]
    I --> J["Softmax"]
    J --> K["Next-Token Probabilities"]

    classDef blue fill:#234B83,color:#fff,stroke:#5C91D5
    classDef yellow fill:#F4C95D,color:#242424,stroke:#D9A72E
    class A,B,C,D,E,F,G,H,I,J blue
    class K yellow
```

The autoregressive training objective:

$$
\mathcal{L}(\theta)
=
-\sum_{t=1}^{T}
\log P_\theta(x_t \mid x_{<t})
$$

---

### Experience

- **ML Researcher Intern** — Food Systems Collective
- **Research Head** — NU PyTorch Campus Lab
- **Former AI/ML Lead** — AWS Learning Club

### Technical Stack

`Python` · `PyTorch` · `Transformers` · `Scikit-learn` · `MLflow` · `NumPy`

---

### Selected Work

Explore my repositories for implementations, experiments, and research-oriented projects.

[GitHub](https://github.com/matthew-sudo2) · [LinkedIn](https://www.linkedin.com/in/matthew-john-bote-5b74b5373/) · [Email](mailto:aujsc.botematthew@gmail.com)

---

*Understanding through mathematics. Validating through experiments.*
