# Welcome to the Research-Discovery-Engine wiki! 

Thanks for joining us on our mission to minimize the uncertainty of the cosmos by accelerating Scientific Research. We combine LLMs, with advanced topic modeling and Active Inference agents to help discover a targeted pathway to maximize the impact of your research. We help researchers explore unseen fields, discover potential hypothesis, and identify collaborators and potential sources of funding. 

# Table of Contents 

# Background Knowledge

[[Key Terms]]

[[Study Guide]]
## Product Roadmap
[[Front End Road Map]]

[[Back End Road Map]]

# User Journeys

## 


## Curiou

## Architecture
[Mermaid Editor](https://www.mermaidchart.com/app/projects/f47c6147-0408-4026-8610-52697c08ad6c/diagrams/7585c1ff-f365-4e4b-882b-04b691ff6847/version/v0.1/edit)

```mermaid
graph TD;
    %% IntelliDE Core
    IDE[IntelliDE Backend Engine] --> TM[Topic Modeling Track]
    IDE --> PDF[PDF Analysis Track]

    %% Topic Modeling Track
    TM --> DB[Database of Reports]
    DB --> MA[Multi-Agent Approach]
    DB --> OKB[Obsidian Knowledge Base]
    MA -- Andrew --> TR[Topic Reconstruction]
    OKB -- Daniel --> KS[Knowledge Structure]
    TR --> UTM[Unified Topic Model]
    KS --> UTM

    %% PDF Analysis Track
    PDF --> PI[User PDF Ingestion]
    PI --> CA[Content Analysis]
    CA --> TE[Topic Extraction]
    TE --> VE[Visualization Engine]

    %% Integration for Demo
    UTM --> ID[Integrated Demo]
    VE --> ID

    %% MKG_Multi_Agent Components
    RC[Raw Conversations] --> PC[process_conversations.py]
    PC --> CL[conversations_list.json]
    CL --> IQ[infer_queries_batch.py]
    IQ --> RR[Research Requests]
    IQ --> NA[Network Analysis]
    IQ --> CUA[Cultural Analysis]
    IQ --> SA[Statistical Analysis]

    %% Output Directories
    subgraph Outputs
    RR --> RRMD[/research_requests/*.md/]
    NA --> VIS[/visualizations/]
    CUA --> CUAD[/cultural_analysis/]
    SA --> STATS[/statistics/]
    end

    %% Future Enhancements
    FE[Future Enhancements] --> AE[Advanced Sentiment Analysis]
    FE --> CV[Custom Visualization Themes]
    FE --> IF[Integration Features/API]

    %% Diffusion-of-Thoughts
    DOT[Diffusion-of-Thoughts] --> NLP[NLP Analysis]
    NLP --> KE[Knowledge Extraction]
    KE --> KG[Knowledge Graph Construction]
    KG --> LG[Logical Graph Generation - Category Theory]

    %% Active Inference
    AI[Active Inference Module] --> HG[Hypothesis Generation]
    HG --> SI[Swarm Intelligence]
    SI --> FK[Formal Knowledge Representation]

    %% Status Legend with adjusted font colors
    style IDE fill:#d5f5e3,stroke:#333,stroke-width:2px,color:#000
    style TM fill:#d5f5e3,stroke:#333,color:#000
    style PDF fill:#d5f5e3,stroke:#333,color:#000
    style DB fill:#f9e79f,stroke:#333,color:#000
    style MA fill:#f5b7b1,stroke:#333,color:#000
    style OKB fill:#d5f5e3,stroke:#333,color:#000
    style TR fill:#f9e79f,stroke:#333,color:#000
    style KS fill:#f9e79f,stroke:#333,color:#000
    style UTM fill:#f9e79f,stroke:#333,color:#000
    style PI fill:#d5f5e3,stroke:#333,color:#000
    style CA fill:#f9e79f,stroke:#333,color:#000
    style TE fill:#f9e79f,stroke:#333,color:#000
    style VE fill:#f9e79f,stroke:#333,color:#000
    style ID fill:#f5b7b1,stroke:#333,color:#000
    style RC fill:#d5f5e3,stroke:#333,color:#000
    style PC fill:#d5f5e3,stroke:#333,color:#000
    style CL fill:#d5f5e3,stroke:#333,color:#000
    style IQ fill:#f9e79f,stroke:#333,color:#000
    style RR fill:#f9e79f,stroke:#333,color:#000
    style NA fill:#f5b7b1,stroke:#333,color:#000
    style CUA fill:#f5b7b1,stroke:#333,color:#000
    style SA fill:#f5b7b1,stroke:#333,color:#000
    style FE fill:#f5b7b1,stroke:#333,color:#000
    style DOT fill:#f9e79f,stroke:#333,color:#000
    style NLP fill:#f9e79f,stroke:#333,color:#000
    style KE fill:#f9e79f,stroke:#333,color:#000
    style KG fill:#f9e79f,stroke:#333,color:#000
    style LG fill:#f5b7b1,stroke:#333,color:#000
    style AI fill:#f9e79f,stroke:#333,color:#000
    style HG fill:#f9e79f,stroke:#333,color:#000
    style SI fill:#f5b7b1,stroke:#333,color:#000
    style FK fill:#f5b7b1,stroke:#333,color:#000


```