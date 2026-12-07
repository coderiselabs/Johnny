# Johnny
Johnny - Simple, Local and Transparent

## Features
- **Simple, Local, Transparent by Design** - Everything is explicit, local, and inspectable.
- **Streamlined for Coding** - Built for software development within a Git repository, without the overhead of a general-purpose AI agent designed to do everything.
- **Folder-Scoped** - Everything lives within the repository folder **.johnny**: configuration, MCP servers, agents, chats, and interaction history without global state.
- **Transparent Interactions** - Chat history and LLM payloads organized in a structured, human-readable JSON file hierarchy.
- **Collaborative Interactions** - Naturally supports multiple users, agents, models, and interfaces, including UI, CLI, API, and MCP.
- **Powerful, Secure Agents** - Autonomous agents operate efficiently and with full control inside secure, isolated containers, without per-action approvals.
- **Single-Tool Runtime** - Every tool call is a context-aware Python script, avoiding dozens of tool definitions that pollute the context.
- **Context Bag** - Fixed-size sliding context window optimized for response quality, preventing context from becoming bloated or rotten.
- **Code Lens** - Gives agents a role-specific view of the repository with read/edit permissions hard-enforced by the container, not merely defined in instructions that agents may ignore.
- **Code Map** - Hierarchical, zoomable maps that capture high-level concepts and design, helping agents read "between the lines of code" and understand the codebase rather than merely retrieve snippets.
- **Local AI Optimized** - Designed to achieve high-quality results with small and medium models without blindly burning tokens.
- **Composable Architecture** - Combine frontends (UI, CLI, HTTP API, MCP) and LLM backends (local or cloud, Completions or Responses APIs) through Johnny's execution runtime.
