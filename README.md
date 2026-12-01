# HenryCrawl YouTube MCP

YouTube comments (with replies) and video transcripts as clean JSON for AI agents, over one remote MCP endpoint. No Google API key, no YouTube quota.

**$9/month = 1,000 credits** · [Buy a key](https://buy.polar.sh/polar_cl_J7fPoc38ZGGEtI4yhNf1KrAKRhK5r1kXpnJhX40JNyZ) · Details: https://henrycrawl-ecommerce-mcp.henrycrawl.workers.dev/youtube-api

## Tools
| Tool | What it returns | Limits | Credits |
|---|---|---|---|
| `youtube_comments` | Comments of a video, Short, playlist or channel: text, likes, reply count, author, date, pinned/hearted; replies optional; sort by top or newest | up to 500 per call, about 10 s per 100; a channel/playlist URL reads its newest 3 videos by default (`max_videos` 1-20) | 1 per 100 comments |
| `youtube_transcript` | Transcript (captions) as plain text with title, channel, duration and language; one video, or up to the 10 newest videos of a channel/playlist (set `max_results`, default 1) | up to 10 videos per call | 1 per video, any length |
| `account_usage` | Credits used and left this month | — | free |

1,000 credits = up to 100,000 comments (when calls return full 100s) or 1,000 transcripts a month. A video with no captions or no comments costs nothing. At most about 500 distinct comments per video (no paging). Live chat and community posts are not read.

Example call:
```json
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"youtube_comments","arguments":{"url":"https://www.youtube.com/watch?v=dQw4w9WgXcQ","max_results":200,"sort":"top"}}}
```

Example prompts: "Summarise the top 200 comments of this video and list the 5 most common complaints." · "Get the transcripts of the 10 newest videos of this channel and list the products mentioned."

## Connect
Streamable HTTP endpoint: `https://henrycrawl-ecommerce-mcp.henrycrawl.workers.dev/mcp`. Send the key as `Authorization: Bearer <key>`, `X-API-Key: <key>`, or the URL parameter `?key=<key>` if your client cannot set headers.

Claude Code:
```bash
claude mcp add --transport http henrycrawl-youtube https://henrycrawl-ecommerce-mcp.henrycrawl.workers.dev/mcp --header "Authorization: Bearer YOUR_LICENSE_KEY"
```
Cursor (`~/.cursor/mcp.json`):
```json
{ "mcpServers": { "henrycrawl-youtube": { "url": "https://henrycrawl-ecommerce-mcp.henrycrawl.workers.dev/mcp", "headers": { "Authorization": "Bearer YOUR_LICENSE_KEY" } } } }
```
Claude Desktop: Settings → Developer → Edit Config, use `npx -y mcp-remote https://henrycrawl-ecommerce-mcp.henrycrawl.workers.dev/mcp --header "Authorization:${HENRYCRAWL_AUTH}"` with `"env": {"HENRYCRAWL_AUTH": "Bearer YOUR_LICENSE_KEY"}`, then restart.

Check it works: ask *"How many credits do I have left?"*; the agent calls `account_usage` (free) and gets `1000` on a fresh key. If it instead says the tool needs a license key and none was sent, the header never reached the server: check the config and restart the client.

`tools/list` works without a key, so you can inspect every tool schema before buying. The endpoint is shared by all HenryCrawl plans (e-commerce, Amazon, YouTube, Phone & Domain), so `tools/list` shows every tool. A $9 key runs only the tools of its own plan; a call to another plan's tool returns that plan's link and costs nothing. The $19 e-commerce key also runs these tools.

## Get a key
Your license key (starts with `HENRY-`) is shown after checkout and in the Polar customer portal `https://polar.sh/tidyware/portal` (Benefits). Polar Software, Inc. is the merchant of record. Cancel any time in the same portal.

## Billing
Credits are per calendar month (UTC) and reset on the 1st; unused credits do not roll over. Credits round up per call, minimum 1 per successful call; failed or empty calls cost 0. 30 calls per minute per key. Every successful data call returns `credits_charged` and `credits_left`.

## Support
`support@tidyware.app` (reply within 1 business day). Refunds asked for within 7 days of a charge are given in full.

Not affiliated with YouTube or Google. Only public comments and captions are read, at request time, without logging in.
