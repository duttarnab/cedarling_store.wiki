```mermaid
graph TB
    subgraph App["Agama Lab Frontend Application"]
       
        subgraph Sections["Main Sections"]
            PolicySection[Policy Designer Section]
            SchemaSection[Schema Registry Section]
            ComplianceSection[Compliance Section]
            DashboardSection[Dashboard Section]
        end
        
    end
    
    PolicySection --> PolicyListPage[Policy List Page]
    PolicySection --> PolicyEditorPage[Policy Editor Page]
    PolicySection --> CedarSchemaEditor[Cedar Schema Editor]
    PolicySection --> TrustEditor[Trusted Issuer Editor]
    PolicySection --> CedarAnalysis[Cedar Analysis Tools]

    
    SchemaSection --> SchemaListPage[Schema List Page]
    SchemaSection --> SchemaEditorPage[Schema Editor Page]
    SchemaSection --> SchemaVersionPage[Version Management Page]
    
    ComplianceSection --> ComplianceMappingPage[Control Mapping Page]
    ComplianceSection --> EvidencePage[Evidence Export Page]
    
    DashboardSection --> DashboardPage[Dashboard Page]
    DashboardPage --> DecisionView[Decision Stream View]
    DashboardPage --> KPIView[KPI View]
    
    style PolicySection fill:#e1f5ff
    style SchemaSection fill:#e3f2fd
    style ComplianceSection fill:#e8f5e9
    style DashboardSection fill:#fff4e1
```

---