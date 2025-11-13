The role of the user logged-in to Gluu Flex Admin UI decides if the user will have access to a certain feature or not. After user authentication the user's role and other claims are packed in bundle of tokens (access_token, id_token and userinfo_token). [Cedarling] (https://docs.jans.io/stable/cedarling) PDP embedded with GUI processes tokens and decides if the action (like Read, Write or Delete) is allowed on this resource. The Cedarling's [Token Based Access Control](https://docs.jans.io/stable/cedarling/#token-based-access-control-tbac-v-application-asserted-identity) (TBAC) is used for managing access control in Gluu Flex Admin UI.

## 

These tokens act RBAC is implemented in this GUI using [Cedarling](https://docs.jans.io/stable/cedarling). The features 

Gluu Flex Admin UI uses [Cedarling's](https://docs.jans.io/stable/cedarling) [Token-Based Access Control (TBAC)](https://docs.jans.io/stable/cedarling/#token-based-access-control-tbac-v-application-asserted-identity) for access control. 