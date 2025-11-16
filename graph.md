```mermaid
graph TB
    %% Users
    Admin[Admin User] --> AdminUI
    ConfigUser[Config User] --> AdminUI
    
    %% Main Applications
    subgraph "Janssen Authentication Server VM"
        AdminUI[Admin UI Web Application]
        
        subgraph "Embedded WASM Component"
            Cedarling[Cedarling<br/>RBAC Engine]
        end
        
        LocalPolicy[Local Policy Store<br/>policy-store.json]
        JanssenAuth[Janssen Auth Server<br/>& OpenID Provider]
    end
    
    %% Remote Components
    subgraph "Agama Lab Environment"
        AgamaLab[Agama Lab Application]
        RemotePolicy[Remote Policy Store<br/>policy-store.json]
    end
    
    %% Data Flows
    AdminUI --> Cedarling
    Cedarling --> LocalPolicy
    Cedarling -.-> RemotePolicy
    AdminUI --> JanssenAuth
    
    %% External Connections
    Cedarling --> AuthAPI[Janssen Auth API]
    AgamaLab --> RemotePolicy
    
    %% Styling
    classDef wasm fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef auth fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef policy fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px
    classDef external fill:#fff3e0,stroke:#e65100,stroke-width:2px
    
    class Cedarling wasm
    class JanssenAuth,JanssenAuth auth
    class LocalPolicy,RemotePolicy policy
    class AgamaLab,Admin,ConfigUser external
```

```mermaid

C4Context
    title Access Control in Gluu Flex Admin UI
    Enterprise_Boundary(flex, "Gluu Flex") {

        Container(JansAuthServer, "Janssen Authentication Server", "Authentication Server and OpenID Provider.")

        Deployment_Node(ConfigApi, "Config Api", "Config Api", "REST Application to manage configuration and other properties of Jans Auth Server.") {
                Component(AdminUIBackend, "Admin UI Backend", "The backend used by Admin UI")

            }
        Deployment_Node(AdminUI, "Admin UI", "Web Application using Config Api to manage configuration and other properties of Jans Auth Server.") {
            Component(Cedarling, "Cedarling", "PDP")

        }

        SystemDb(Persistence, "Jans Persistence", "Persistence used by Jans Auth Server.")
        Component(PolicyStore, "Default Policy Store", "Default Policy Store JSON File.")

    }

    System_Boundary(AgamaLab, "Agama Lab", "Config Api", "Multi featured web application.") {
                Component(PolicyDesigner, "PolicyDesigner", "Policy Designer for Cedarling")

            }

    System_Boundary(GitHub, "GitHub") {
            Component(PolicyStoreProject, "Policy Store Project", "GitHub repository for storing remote Policy Stores")

        }

    
```