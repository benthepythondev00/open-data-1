# ChatGPT setup for Open Data 1: Library, Museum, Science, Space & Stats (20 Tools)

Open Settings -> Connectors -> Advanced -> Developer mode -> Create connector.

- Name: `open-data-1`
- MCP server URL: `https://open-data-1.mcpize.run/mcp`
- Authentication: `Authorization: Bearer YOUR_MCPIZE_API_KEY` when custom headers are available
- Key: https://mcpize.com/mcp/open-data-1

For the OpenAI Responses API, copy `configs/chatgpt-responses-api.json` into the request `tools` array and replace `YOUR_MCPIZE_API_KEY`. Keyless x402 pay-per-call is $0.01 USDC on Base per call.
