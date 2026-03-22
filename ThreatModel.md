# Week 3: Threat Model Diagram

This diagram represents the data flow, trust boundaries, and potential attack vectors for the Secure Digital Voting System.

```mermaid
graph TD
    subgraph "Untrusted Zone (User)"
        V[Voter Browser/Client]
    end

    subgraph "Trust Boundary A (Network/API)"
        direction TB
        subgraph "Application Zone (Server)"
            API[Vote Submission API]
            TM[Tallying Module - Restricted Access]
            Auth[Auth Service - bcrypt]
        end
    end

    subgraph "Trust Boundary B (Internal Data Store)"
        DB[(Database: Encrypted Ballots & Public Keys)]
        KS[Secure Key Storage - Private Keys]
    end

    %% Data Flows
    V -->|1. Credentials| Auth
    V -->|2. RSA Signed & Encrypted Ballot| API
    API -->|3. Check Double Voting| DB
    API -->|4. Store Ballot| DB
    TM -.->|5. Only after Election Closure| KS
    TM -->|6. Decrypt & Tally| DB
    
    %% Styling for clarity
    style V fill:#f9f,stroke:#333,stroke-width:2px
    style KS fill:#f66,stroke:#333,stroke-width:4px
    style TM fill:#fff,stroke:#333,stroke-dasharray: 5 5
