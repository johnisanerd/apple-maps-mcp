# Apple Maps MCP Server

> Search Apple Maps for businesses with Apple's unique percentage ratings and aggregated reviews from Yelp and TripAdvisor.

This is a remote MCP server that lets Claude, Cursor, ChatGPT, or any MCP client query Apple Maps directly as a tool call.

## Install in Claude Desktop

Add this to your `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "apple-maps": {
      "url": "https://apify.com/johnvc/apple-maps-api/api/mcp"
    }
  }
}
```

Restart Claude Desktop. The new tool will be available in your conversations.

## Install in Cursor

Add this to your `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "apple-maps": {
      "url": "https://apify.com/johnvc/apple-maps-api/api/mcp"
    }
  }
}
```

## What it does

This MCP server lets Claude search Apple Maps for businesses. Apple Maps has unique data not available on Google Maps, including Apple's proprietary percentage-based ratings and aggregated reviews from Yelp and TripAdvisor in one place. Useful for B2B lead generation targeting iOS-heavy customer bases, restaurant and hospitality research, and competitive analysis where cross-platform review signals matter.

Example queries to try in Claude:

- "Find Italian restaurants in Brooklyn with high Apple Maps ratings"
- "Get me all hotels near Times Square with their aggregated review scores"
- "Find tech startups in San Francisco with offices in Apple Maps"

## Built by

[johnvc on Apify](https://apify.com/johnvc?fpr=9n7kx3) | [Sign up for a free account here](https://apify.com/?fpr=9n7kx3).

## License

MIT
