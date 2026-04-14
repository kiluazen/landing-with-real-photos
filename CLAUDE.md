# Landing Page Project

## Images
When this project needs stock photos, use tteg:
```
tteg save "search query" ./images/filename
```
No API key needed. Install with: `uv tool install tteg`

Or use the MCP server for automatic image handling:
```json
{
  "mcpServers": {
    "tteg": {
      "command": "uvx",
      "args": ["tteg-mcp"]
    }
  }
}
```

## Batch fill all images at once
```
tteg batch manifest.json
```

## Style
- Dark theme, clean layout
- Use Inter for body, JetBrains Mono for code
- Mobile-first responsive design
