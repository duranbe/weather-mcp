
## MCP 

https://modelcontextprotocol.io/docs/develop/build-server

#### How does Claude Desktop or any other tools (Amazon Q) - knows about MCP 

Config 
```json
{
  "mcpServers": {
    "weather": {
      "command": "uv",
      "args": [
        "--directory",
        "/ABSOLUTE/PATH/TO/PARENT/FOLDER/weather",
        "run",
        "weather.py"
      ]
    }
  }
}
```