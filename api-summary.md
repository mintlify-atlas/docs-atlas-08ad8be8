# API Reference Documentation - Summary

Created 13 comprehensive API reference pages for Cloudflare Agents:

## Core Agent APIs

1. **agent-class.mdx** - Agent base class documentation
   - Properties (state, env, ctx, mcp, observability)
   - Static options configuration
   - Core methods (setState, sql, schedule, queue, retry, runWorkflow, etc.)
   - Lifecycle hooks (onConnect, onMessage, onClose, onRequest, onStart, onEmail)
   - State management hooks (onStateChanged, validateStateChange)
   - Workflow callbacks (onWorkflowProgress, onWorkflowComplete, onWorkflowError)
   - Connection management

2. **routing.mdx** - HTTP request and email routing
   - routeAgentRequest() with standard and custom routing
   - getAgentByName() for manual agent access
   - getCurrentAgent() for context access
   - Custom routing patterns and examples

3. **state.mdx** - State management
   - setState() and state property
   - State lifecycle hooks (validateStateChange, onStateChanged)
   - Client-side state sync (useAgent, AgentClient)
   - Connection-level state and readonly connections
   - State persistence and broadcasting

4. **callable.mdx** - @callable decorator
   - Basic and streaming callable methods
   - Decorator options (description, streaming)
   - Client-side calling (useAgent, AgentClient)
   - StreamingResponse API
   - Type safety and error handling

## Client APIs

5. **agent-client.mdx** - AgentClient class (vanilla JS/Node)
   - Constructor options (host, agent, name, basePath, etc.)
   - Properties (agent, name, identified, ready)
   - Methods (call, setState, close)
   - Events (onopen, onmessage, onclose, onerror)
   - Identity management and state synchronization

6. **use-agent-hook.mdx** - React hook
   - Options (agent, name, basePath, query, cacheTtl, etc.)
   - Return value (agent, name, setState, call, stub)
   - Advanced usage (custom routing, async queries, conditional connection)
   - Streaming RPC and connection state
   - Query caching and error handling

7. **use-agent-chat-hook.mdx** - AI chat React hook
   - Options (agent, name, initialMessages, callbacks)
   - Return value (messages, input, handlers, isLoading)
   - Basic usage, streaming, programmatic messages
   - Error handling and completion callbacks

## MCP (Model Context Protocol)

8. **mcp-agent.mdx** - McpAgent base class
   - Abstract members (server, init)
   - Methods (elicitInput, getTransportType, getSessionId)
   - Static methods (serve, serveSSE)
   - Lifecycle hooks
   - Transport types (streamable-http, SSE, RPC)
   - Full example with tool implementations

9. **mcp-client-manager.mdx** - MCPClientManager
   - Registration & connection (registerServer, connectToServer, discoverIfConnected)
   - Listing resources (listTools, listPrompts, listResources, listServers)
   - Calling tools (callTool, getPrompt, readResource)
   - AI SDK integration (getAITools)
   - Connection management (waitForConnections, closeConnection)
   - OAuth flow handling

## Advanced Features

10. **scheduling.mdx** - Task scheduling
    - schedule() method with all variants (one-time, delayed, cron, interval)
    - Callback implementation
    - Retry options
    - Managing schedules (query, cancel, update)
    - Queue vs schedule comparison
    - Natural language scheduling with AI

11. **workflows.mdx** - AgentWorkflow class
    - Type parameters (AgentType, Params, ProgressType)
    - Properties (agent, workflowId, workflowName)
    - AgentWorkflowStep methods (reportComplete, reportError, sendEvent, updateAgentState)
    - Protected methods (reportProgress, broadcastToClients, waitForApproval)
    - Running workflows from Agents
    - Agent callbacks for workflow events

12. **email.mdx** - Email routing
    - routeAgentEmail() with resolver patterns
    - Email resolvers (createAddressBasedEmailResolver, createSecureReplyEmailResolver, createCatchAllEmailResolver)
    - Secure reply flow with signing
    - Email utilities (isAutoReplyEmail)
    - onEmail() handler
    - AgentEmail type reference
    - Security best practices

13. **observability.mdx** - Observability events
    - Event channels (state, rpc, message, schedule, lifecycle, workflow, mcp, email)
    - subscribe() function
    - Event types with payloads (state, RPC, lifecycle, schedule, workflow, MCP, email)
    - Custom observability implementation
    - Tail Workers integration
    - Event structure and best practices

## Key Features

- **Extracted from actual source code** - All type signatures, method signatures, parameters, and return types are accurate
- **Comprehensive examples** - Real-world usage patterns for each API
- **Type safety** - Full TypeScript type information with ParamField and ResponseField
- **Best practices** - Do's and don'ts for each feature
- **Cross-references** - Related pages linked at the bottom of each document
- **Frontmatter** - Every page has title and description for navigation
- **Expandable sections** - Used for complex nested types
- **Warnings and notes** - Highlighted important information
- **Full examples** - Complete, working code samples

All pages are ready for immediate use in the Mintlify documentation site at ~/workspace/docs/api/.