```mermaid
    title Access Control in Gluu Flex Admin UI
    Enterprise_Boundary(flex, "Gluu Flex") {

        Container(JansAuthServer, "Janssen Authentication Server", "Auth Server and OpenID Provider")

        Deployment_Node(ConfigApi, "Config Api", "Config Api", "REST Application to manage configuration of Jans Auth Server") {
                Component(AdminUIBackend, "Admin UI Backend", "The backend used by Admin UI")

            }
        Deployment_Node(AdminUI, "Admin UI", "Web Application using Config Api for Jans Server configuration") {
            Component(Cedarling, "Cedarling", "PDP")

        }

        SystemDb(Persistence, "Jans Persistence", "Persistence used by Jans Auth Server")
        Component(PolicyStore, "Default Policy Store", "Default Policy Store JSON File")

    }

    System_Boundary(AgamaLab, "Agama Lab", "Config Api", "Multi featured web application") {
                Component(PolicyDesigner, "PolicyDesigner", "Policy Designer for Cedarling")

            }

    System_Boundary(GitHub, "GitHub") {
            Component(PolicyStoreProject, "Policy Store Project", "GitHub repository for storing remote Policy Stores")

        }

    BiRel(AdminUI, AdminUIBackend, "Request for Policy Store")
    Rel(AdminUIBackend, PolicyStore, "Use default Policy Store if remote Policy Store URL not configured")
    Rel(AdminUIBackend, PolicyStoreProject, "Use remote Policy Store if remote Policy Store URL is configured")
```
