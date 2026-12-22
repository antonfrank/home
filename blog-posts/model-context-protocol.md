AI applications become more useful when they can work with information and services beyond the current conversation. But connecting every assistant to every file store, database, and business tool through a one-off integration does not scale well. The **[Model Context Protocol (MCP)](/ai-lexicon#mcp-model-context-protocol)** is an open standard for making those connections in a consistent way.

MCP is sometimes compared to USB-C: it standardizes how two sides connect. The comparison is only an analogy. MCP is a software protocol, not a cable, an AI model, or a security policy.

## The host, client, and server

An [MCP](/ai-lexicon#mcp-model-context-protocol) **host** is the AI application a person uses, such as a chat app or coding assistant. The host manages the conversation and creates an MCP **client** for each server it connects to. The client maintains that server connection and passes requests and results between the host and server.

An MCP **server** is a program that exposes capabilities to a client. It can run locally as a process on the user's machine or remotely as a service. A host can connect to several servers, each focused on a different system, such as project files, an issue tracker, or a company knowledge base.

Think of the host as the application's agent runtime (or harness): it coordinates model calls, context, and tools. The MCP client lives inside the host; the model does not talk to it directly. The host discovers server tools and presents their names, descriptions, and input schemas through the model provider's [tool-calling](/ai-lexicon#tool-use) interface. The model sees those capabilities, not the MCP connection itself.

<div class="article-figure"><img src="blog-posts/mcp-architecture.svg" alt="MCP architecture: an AI host connects through an MCP client to servers that expose tools, resources, and prompts for external systems."><a href="#mcp-architecture" role="button" tabindex="0" class="article-figure-expand" aria-label="View full size"><span aria-hidden="true">⛶</span></a></div>

## What a server can offer

[MCP](/ai-lexicon#mcp-model-context-protocol) defines three familiar building blocks:

- **Tools** let an AI application request an action, such as searching issues, querying a database, or creating a draft. A tool has a name, description, and structured input. Some actions can change data, so hosts should make consequential calls visible and ask for approval when appropriate.
- **Resources** make information available to the application, such as a document, database schema, or API response. The host decides how to select and include that context in the conversation.
- **Prompts** are reusable, named templates that people can choose to start a task in a particular way.

These are capabilities a server may support; MCP does not require every server to implement all of them. Clients can discover what is available and use only the features they understand.

## What happens during a request

Imagine asking a coding assistant to find a recent bug report and prepare a fix. The host's MCP client discovers available tools by sending the standard `tools/list` method. The server returns a JSON-RPC response with a `tools` array; each tool has a name, description, and `inputSchema` written as JSON Schema. A shortened response might look like this:

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "tools": [{
            "name": "search_issues",
            "description": "Search project issues",
            "inputSchema": {
                "type": "object",
                "properties": {
                    "query": { "type": "string" }
                },
                "required": ["query"]
            }
        }]
    }
}
```

The host maps these definitions into the tool format expected by its model provider. The model sees the tool's name, description, and input schema, not the MCP message or client. If the model requests a tool, the host translates that request into [MCP](/ai-lexicon#mcp-model-context-protocol)'s `tools/call` method; the client sends it to the server and returns the result to the host.

[MCP](/ai-lexicon#mcp-model-context-protocol) uses JSON-RPC 2.0 message structures for requests and results. For a local server, the usual transport is **stdio**, where the host communicates with a server process over standard input and output. For remote servers, MCP supports **Streamable HTTP**, which carries protocol messages over HTTP and can support streaming. The transport changes; the purpose of the protocol remains the same: agree on how capabilities are discovered and used.

## What MCP does not do

[MCP](/ai-lexicon#mcp-model-context-protocol) does not make an AI model smarter, decide which context is relevant, or guarantee that a tool is safe. It standardizes the connection and the shape of the exchange. The host still controls how server capabilities are presented to a model, and the server still needs to enforce its own permissions.

This distinction also separates MCP from **[tool calling](/ai-lexicon#tool-use)**. Tool calling is a model or AI platform feature for requesting functions. MCP is a protocol that helps an application discover and connect to external servers that provide functions, data, and prompt templates. An application can use MCP to find tools and still choose a different mechanism to pass them to its model.

## Trust is still part of the design

An [MCP](/ai-lexicon#mcp-model-context-protocol) server can expose useful access, but that access should be deliberate. Before running a local server, review its **source** (the code or package it comes from) and **launch command** (the executable and arguments the host uses to start it). With stdio, that command starts the process the host communicates with; the process may run with the privileges of the user who started it. For remote servers, verify the service and its authentication flow. [Keep permissions narrow](/ai-lexicon#least-privilege-agent-permissions), distinguish read-only tools from actions that write or send data, and make important operations visible to the person using the host.

MCP makes integrations more consistent; it does not remove the need to decide which servers and actions to trust. That is the practical value of the protocol: one common connection model, while each host and server remains responsible for the choices at its own boundary.

## Further reading

- [What is MCP?](https://modelcontextprotocol.io/introduction)
- [MCP architecture overview](https://modelcontextprotocol.io/docs/learn/architecture)
- [MCP security best practices](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices.md)
