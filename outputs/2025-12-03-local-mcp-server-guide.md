# Guide: Creating a Local MCP Server for VS Code Copilot

**Date**: 2025-12-03
**Author**: @writing

This guide provides a comprehensive overview of how to create, configure, and use a local Model Context Protocol (MCP) server to extend VS Code Copilot's capabilities with custom tools.

## 1. What is the architecture of an MCP server?

The Model Context Protocol (MCP) uses a client-server architecture to connect an AI application like VS Code Copilot (the "Host") with external tools and data.

*   **Participants**:
    *   **MCP Host**: The AI application itself (e.g., VS Code).
    *   **MCP Client**: A component within the Host that communicates with MCP servers.
    *   **MCP Server**: A separate program providing tools and resources for the AI to use.

*   **Communication**:
    *   **Data Layer**: Uses JSON-RPC 2.0 to structure messages.
    *   **Transport Layer**: Manages message exchange. For local servers, this is typically `stdio` (standard input/output).

*   **Primitives**:
    *   **Tools**: Functions the AI can execute (e.g., `getCurrentTime`).
    *   **Resources**: Data sources the AI can read.
    *   **Prompts**: Reusable interaction templates.

## 2. How do I create a minimal local MCP server?

You can create a server using the official MCP SDKs. This guide uses the Python SDK.

**Prerequisites**:
*   Python 3.8+
*   Install the MCP Python SDK:
    ```bash
    pip install modelcontextprotocol
    ```

**Steps**:

1.  **Create a Python file** (e.g., `mcp_server.py`).
2.  **Import `FastMCP`**: A high-level class for creating servers.
3.  **Instantiate the server**: Create an instance of `FastMCP`.
4.  **Define a tool**: Use the `@mcp.tool()` decorator on a function.
5.  **Run the server**: Call `mcp.run()` to start the server and listen for requests over `stdio`.

## 3. How do I create a custom "get timestamp" tool?

The following runnable example creates a server and defines a tool that returns the current date and time.

**File**: `mcp_server.py`
```python
import datetime
from mcp.server.fastmcp import FastMCP

# 1. Instantiate the MCP Server with a name, description, and version
mcp = FastMCP(
    "TimestampServer",
    "A simple server providing the current time.",
    "1.0.0"
)

# 2. Define a custom tool using the decorator
@mcp.tool()
def get_current_timestamp() -> str:
    """
    Returns the current date and time in 'YYYY-MM-DD HH:MM:SS' format.
    """
    return datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")

# 3. Main entry point to run the server
if __name__ == "__main__":
    # This starts the server and makes it listen on stdio
    mcp.run()
```

**To Run**: Execute `python mcp_server.py` in your terminal. The server will start and wait for a client connection.

## 4. How is a local server registered with VS Code?

A local MCP server is made visible to VS Code by a **VS Code extension**. The extension is responsible for:

1.  **Starting the Server**: The extension's code spawns the MCP server (e.g., `python mcp_server.py`) as a child process.
2.  **Connecting to Stdio**: The extension connects the VS Code MCP client to the child process's standard input and output.
3.  **Declaring the Server**: The extension contributes an `mcpServer` entry in its `package.json` file, which informs VS Code about the server it provides.

Users do not manually register servers; they install the extension that provides the server.

## 5. What is the purpose of `mcp.json`?

The `mcp.json` file is **not used by a server provider**. It is a configuration file used by a **VS Code extension that wants to *consume* tools from an existing MCP server**.

For the purpose of creating your own local server and tools, you do not need to create an `mcp.json` file.

## 6. What is the security and trust model?

*   **Local Servers**: Trust is established when the user installs the VS Code extension providing the server. VS Code will ask the user for permission before a tool from a new server is used for the first time.
*   **Remote Servers**: The MCP specification recommends **OAuth 2.0** for secure authentication and authorization.

## 7. Where is the official documentation?

*   **MCP Specification**: [https://modelcontextprotocol.io/](https://modelcontextprotocol.io/)
*   **VS Code Extension Guide**: [https://code.visualstudio.com/api/extension-guides/mcp-servers](https://code.visualstudio.com/api/extension-guides/mcp-servers)
*   **Python SDK Repository**: [https://github.com/modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk)
*   **TypeScript SDK Repository**: [https://github.com/modelcontextprotocol/typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk)
