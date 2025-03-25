# Welcome to the Research-Discovery-Engine wiki! 

Thanks for joining us on our mission to minimize the uncertainty of the cosmos by accelerating Scientific Research. We combine LLMs, with advanced topic modeling and Active Inference agents to help discover a targeted pathway to maximize the impact of your research. We help researchers explore unseen fields, discover potential hypothesis, and identify collaborators and potential sources of funding. 

# Table of Contents 
## Product Roadmap
[[Front End Road Map]]

## Architecture
```mermaid
graph TD
    A[IntelliDE Backend Engine] --> B[Topic Modeling Track]
    A --> C[PDF Analysis Track]
    
    %% Topic Modeling Track
    B --> D[Database of Reports]
    D --> E[Multi-Agent Approach]
    D --> F[Obsidian Knowledge Base]
    E -- Andrew --> G[Topic Reconstruction]
    F -- Daniel --> H[Knowledge Structure]
    G --> I[Unified Topic Model]
    H --> I
    
    %% PDF Analysis Track
    C --> J[User PDF Ingestion]
    J --> K[Content Analysis]
    K --> L[Topic Extraction]
    L --> M[Visualization Engine]
    
    %% Integration for Demo
    I --> N[Integrated Demo]
    M --> N
    
    %% Description Boxes
    style A fill:#f9d5e5,stroke:#333,stroke-width:2px
    style B fill:#d0e0e3,stroke:#333,stroke-width:1px
    style C fill:#d0e0e3,stroke:#333,stroke-width:1px
    style N fill:#d5f5e3,stroke:#333,stroke-width:2px
```