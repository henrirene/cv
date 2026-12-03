graph TD
    %% Phase 1: Clearing
    subgraph Phase_1_Clearing [Phase 1: Business Case Clearing]
        A[Input: Business Case / Problem Statement] --> B{Feasibility & Impact Analysis}
        B -- Reject/Refine --> C[Return to Stakeholders for Clarification]
        B -- Approved --> D[Define Business Objectives & Scope]
    end

    %% Phase 2: Analysis
    subgraph Phase_2_Analysis [Phase 2: Business Analysis & Modeling]
        D --> E[Process Modeling <br/>BPMN / UML]
        E --> F[Identify Stakeholder Needs & Constraints]
    end

    %% Phase 3: Requirements Creation
    subgraph Phase_3_Creation [Phase 3: Requirements Creation]
        F --> G[Define Business Requirements]
        G --> H[Decompose into User Stories / Use Cases]
        H --> I[Technical Task Breakdown <br/>API/Logic/Database]
    end

    %% Final Output
    I --> J[Implementation-Ready Backlog]
    
    %% Styling
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style J fill:#00ff00,stroke:#333,stroke-width:4px
    style Phase_1_Clearing fill:#e1f5fe,stroke:#01579b
    style Phase_2_Analysis fill:#fff3e0,stroke:#e65100
    style Phase_3_Creation fill:#e8f5e9,stroke:#1b5e20