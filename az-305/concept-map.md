# 🗺️ Concept Map — AZ-305 Relações Visuais

## Domain 1: Identity, Governance, Monitoring

```mermaid
graph TD
    A["🔑 Identity Management"] --> B["Azure Entra ID"]
    A --> C["Users & Groups"]
    A --> D["Service Principals"]
    
    B --> E["Authentication"]
    B --> F["Authorization RBAC"]
    
    G["🛡️ Governance"] --> H["Azure Policy"]
    G --> I["Resource Tags"]
    
    J["📊 Monitoring"] --> K["Azure Monitor"]
    J --> L["Activity Log"]
    
    style A fill:#e1f5ff
    style G fill:#f3e5f5
    style J fill:#fff3e0
```

## Domain 2: Data Storage

```mermaid
graph TD
    A["💾 Data Storage"] --> B["Relational Databases"]
    A --> C["Non-Relational Databases"]
    A --> D["Unstructured Storage"]
    
    B --> E["SQL Database"]
    C --> F["Cosmos DB"]
    D --> G["Blob Storage"]
    
    style A fill:#e8f5e9
```

## Domain 3: Business Continuity

```mermaid
graph TD
    A["🛠️ Business Continuity"] --> B["RTO/RPO Objectives"]
    A --> C["Redundancy Strategies"]
    
    C --> D["High Availability"]
    C --> E["Disaster Recovery"]
    
    D --> F["Availability Zones"]
    E --> G["Geo-Replication"]
    
    style A fill:#fff8e1
```

## Domain 4: Infrastructure

```mermaid
graph TD
    A["⚙️ Compute Infrastructure"] --> B["Virtual Machines"]
    A --> C["App Service"]
    A --> D["Functions"]
    A --> E["AKS"]
    
    F["🌐 Networking"] --> G["VNet & Subnets"]
    F --> H["Load Balancing"]
    F --> I["Hybrid Connectivity"]
    
    style A fill:#e0f2f1
    style F fill:#ede7f6
```

**Referência:** [Microsoft Learn Architecture Center](https://learn.microsoft.com/azure/architecture/)
