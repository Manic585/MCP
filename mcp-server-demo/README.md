# MCP Server Demo - Test-Demo Calculator

A beginner-friendly introduction to **Model Context Protocol (MCP)** servers using FastMCP.

---

## What is Model Context Protocol (MCP)?

**MCP** is a standardized protocol that allows AI assistants (like Claude, ChatGPT) to safely interact with external tools and data sources. Think of it as a bridge between AI models and your applications.

### Key Concepts:
- **Server**: Exposes tools, resources, or prompts that AI can use
- **Client**: An AI assistant or application that calls the server
- **Tool**: A function the server exposes (e.g., `add`, `subtract`)
- **Transport**: How client and server communicate:
  - **stdio**: Standard input/output (simplest, recommended for testing)
  - **SSE**: Server-Sent Events (HTTP streaming)
  - **Streamable HTTP**: Stateless HTTP (for deployment)

---

## Project Structure

```
mcp-server-demo/
├── main.py                 # MCP Server with Calculator tools
├── client-stdin.py         # Example client that calls the server
├── pyproject.toml          # Project dependencies
├── README.md               # This file
└── .venv/                  # Virtual environment (created during setup)
```

---

## Setup Instructions

### Step 1: Ensure Python 3.14+ is installed
```bash
python --version
```

If you have an older version, install Python 3.14+.

### Step 2: Create a virtual environment
```bash
python -m venv .venv
```

### Step 3: Activate the virtual environment

**On macOS/Linux:**
```bash
source .venv/bin/activate
```

**On Windows:**
```bash
.venv\Scripts\activate
```

You should see `(.venv)` in your terminal prompt.

### Step 4: Install dependencies
```bash
pip install -e .
```

This installs the project and all dependencies from `pyproject.toml`:
- **mcp[cli]>=1.28.0**: The Model Context Protocol SDK with CLI tools
- **nest_asyncio>=1.5.6**: Allows async code to run in certain environments

---

## Understanding the Server (`main.py`)

The server uses **FastMCP**, a simple wrapper around the MCP protocol.

```python
from mcp.server.fastmcp import FastMCP

# Create server named "Calculator"
mcp = FastMCP(name="Calculator")

# Define a tool using a decorator
@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two numbers together"""
    return a + b
```

**How it works:**
1. `FastMCP(name="Calculator")` creates a new MCP server
2. `@mcp.tool()` decorator registers functions as callable tools
3. `mcp.run(transport="stdio")` starts the server listening on stdio

### Available Tools in This Demo:
- **`add(a, b)`**: Returns a + b
- **`subtract(a, b)`**: Returns a - b

---

## Running the Server

### Option 1: Run with stdio transport (simplest, for testing)

```bash
python main.py
```

You'll see:
```
Running server with stdio transport
```

The server is now listening on stdin/stdout and waiting for requests.

### Option 2: Run with SSE transport (HTTP endpoint)

Edit `main.py` and change:
```python
transport = "sse"  # instead of "stdio"
```

Then run:
```bash
python main.py
```

The server listens at `http://127.0.0.1:8050/sse` (port 8050 as configured).

### Option 3: Run with Streamable HTTP transport (stateless)

Edit `main.py` and change:
```python
transport = "streamable-http"
```

---

## Running a Client

The `client-stdin.py` file demonstrates how to connect to your MCP server and call tools.

### Step 1: Open a second terminal

Keep the server running in terminal 1, then open terminal 2.

### Step 2: Activate the virtual environment in terminal 2
```bash
source .venv/bin/activate
```

### Step 3: Run the client
```bash
python client-stdin.py
```

### Expected Output:
```
Available tools:
  - add: Add two numbers together
  - subtract: Subtract two numbers together
2 + 3 = 5
```

**What happened:**
1. Client connected to the server via stdio
2. Client listed all available tools
3. Client called `add(2, 3)` and got the result

---

## Understanding the Client (`client-stdin.py`)

```python
import asyncio
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

async def main():
    # Define how to connect to the server
    server_params = StdioServerParameters(
        command=sys.executable,  # Python interpreter
        args=["-u", "main.py"],   # Run main.py
    )

    # Connect and initialize
    async with stdio_client(server_params) as (read_stream, write_stream):
        async with ClientSession(read_stream, write_stream) as session:
            await session.initialize()

            # List tools
            tools_result = await session.list_tools()
            for tool in tools_result.tools:
                print(f"  - {tool.name}: {tool.description}")

            # Call a tool
            result = await session.call_tool("add", arguments={"a": 2, "b": 3})
            print(f"2 + 3 = {result.content[0].text}")
```

**Key components:**
- `StdioServerParameters`: Tells the client how to start the server
- `stdio_client()`: Connects via stdin/stdout
- `session.list_tools()`: Get all available tools
- `session.call_tool()`: Call a specific tool with arguments

---

## Adding Your Own Tools

Want to add a new tool? Edit `main.py`:

```python
@mcp.tool()
def multiply(a: int, b: int) -> int:
    """Multiply two numbers"""
    return a * b
```

That's it! The new tool is automatically registered. Restart both server and client to see it.

---

## Transport Comparison

| Transport | Use Case | Pros | Cons |
|-----------|----------|------|------|
| **stdio** | Local testing, debugging | Simple, no network | Can't use remotely |
| **SSE** | Production with AI platforms | HTTP-based, streaming | Requires running HTTP server |
| **Streamable HTTP** | Stateless deployment | Scalable, cloudready | More complex setup |

---

## Troubleshooting

### "ModuleNotFoundError: No module named 'mcp'"
- Ensure `.venv` is activated: `source .venv/bin/activate`
- Reinstall: `pip install -e .`

### Client can't connect to server
- Server must be running in another terminal
- Check that both are using the same `.venv`
- Verify `main.py` has `transport = "stdio"`

### "TypeError: cannot create weak reference to 'NoneType'"
- This was an issue with `nest_asyncio` in certain Python versions
- It's already fixed in the current `client-stdin.py`
- If you still see it, update dependencies: `pip install --upgrade mcp nest_asyncio`

### Port 8050 already in use (SSE transport)
- Change the port in `main.py`:
  ```python
  mcp = FastMCP(name="Calculator", port=9000)
  ```

---

## Next Steps

1. **Explore the MCP spec**: https://modelcontextprotocol.io/
2. **Add more tools**: Try adding division, power, or other operations
3. **Try SSE transport**: See how HTTP streaming works
4. **Integrate with Claude**: Use the MCP server with Claude Desktop or API

---

## Resources

- **MCP Documentation**: https://modelcontextprotocol.io/
- **FastMCP Source**: https://github.com/modelcontextprotocol/python-sdk
- **Python Asyncio Docs**: https://docs.python.org/3/library/asyncio.html

---

## Questions?

This project is a learning tool. Experiment, break things, and learn how MCPs work!
