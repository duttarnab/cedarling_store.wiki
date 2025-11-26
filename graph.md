```mermaid
sequenceDiagram
    title Simple MCP Workflow
    participant User
    participant Host as Host Application (e.g., Claude Desktop, Cursor)
    participant Client as MCP Client
    participant Server as MCP Server
    participant Ext as External System/Tool

    User -->> Host: User prompt/request
    Host ->> Client: Forward request to MCP client
    Note over Host,Client: Client embeds tool schema into LLM system prompt

    activate Client
    Client ->> Server: (tools/list) Discover available actions
    Server -->> Client: Return list of tools (name, description, schema)
    deactivate Client

    Note over Client, Server: LLM decides which tool to use and generates structured call

    activate Client
    Client ->> Server: (tools/call) Invoke a specific tool with arguments
    Server ->> Ext: Delegate task to an external system (e.g., File system, Database)
    activate Server
    Ext -->> Server: Return result of the action
    deactivate Server
    Server -->> Client: Return result to the client

    deactivate Client
    Host -->> User: Provide enhanced AI response
```
