```mermaid
C4Context
    title Access Control in Gluu Flex Admin UI

    Enterprise_Boundary(flex, "Gluu Flex") {
        Container(JansAuthServer, "Janssen Authentication Server", "Auth Server and OpenID Provider")
        
        ContainerDb(Persistence, "Jans Persistence", "Persistence used by Jans Auth Server")
        
        Container_Boundary(ConfigApiBoundary, "Config API") {
            Container(AdminUIBackend, "Admin UI Backend", "The backend used by Admin UI")
        }
        
        Container_Boundary(AdminUIBoundary, "Admin UI") {
            Container(Cedarling, "Cedarling", "PDP")
        }
        
        ContainerDb(PolicyStore, "Default Policy Store", "Default Policy Store JSON File")
    }

    Enterprise_Boundary(AgamaLab, "Agama Lab") {
        Container(PolicyDesigner, "Policy Designer", "Policy Designer for Cedarling")
    }

    Enterprise_Boundary(GitHub, "GitHub") {
        ContainerDb(PolicyStoreProject, "Policy Store Project", "GitHub repository for storing remote Policy Stores")
    }

       Rel(AdminUIBackend, PolicyStore, "Use default Policy Store if remote Policy Store URL not configured")
    Rel(AdminUIBackend, PolicyStoreProject, "Use remote Policy Store if remote Policy Store URL is configured")
    Rel(AdminUIBackend, Cedarling, "Request authorization decisions")
    Rel(Cedarling, PolicyStore, "Read policies for authorization")
    Rel(Cedarling, PolicyStoreProject, "Read policies for authorization")
    Rel(PolicyDesigner, PolicyStoreProject, "Manage and update policies")
```
