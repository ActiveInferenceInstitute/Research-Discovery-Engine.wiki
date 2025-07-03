graph LR;
  A[Discovery Engine Core] --> B[Conceptual Ecology]
  A --> C[Knowledge-Gap Engine]
  A --> D[Causal Trajectory Synthesis]
  A --> E[CT-GIN Framework]
  A --> F[Active Inference Agents]
  
  subgraph “Borrowed Disciplines”
    G[Network Science]
    H[Graph Theory]
    I[Information Theory]
    J[Category Theory]
    K[Machine Learning]
    L[Reinforcement Learning]
    M[Statistical Physics]
  end
  
  B --> G
  C --> G
  C --> H
  C --> I
  D --> H
  E --> J
  F --> M
  F --> L
  F --> K