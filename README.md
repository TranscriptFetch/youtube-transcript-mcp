<p align="center">
  <img src="https://raw.githubusercontent.com/TranscriptFetch/youtube-transcript-mcp/main/assets/logo.png" alt="TranscriptFetch" width="84" height="84" />
</p>

# YouTube Transcript MCP Server

Give Claude, Cursor, ChatGPT or any MCP client the transcript of any YouTube video, channel or playlist.

It's a hosted [YouTube MCP server](https://transcriptfetch.com/youtube-mcp-server?utm_source=github&utm_medium=mcp&utm_campaign=youtube-transcript-mcp) run by [TranscriptFetch](https://transcriptfetch.com/?utm_source=github&utm_medium=mcp&utm_campaign=youtube-transcript-mcp), so there's nothing to install, and it keeps working from cloud servers where YouTube blocks `youtube-transcript-api` and `yt-dlp`.

```
https://transcriptfetch.com/mcp
```

Streamable HTTP. OAuth on claude.ai, an API key everywhere else ([50 free credits](https://transcriptfetch.com/sign-up?utm_source=github&utm_medium=mcp&utm_campaign=youtube-transcript-mcp)).

## Connect

**Claude (claude.ai and Claude Desktop):** add it from Claude's connector directory, [claude.ai/directory/transcriptfetch](https://claude.ai/directory/transcriptfetch), and sign in. No key needed.

**Claude Code**

```bash
claude mcp add --transport http transcriptfetch https://transcriptfetch.com/mcp \
  --header "Authorization: Bearer tf_live_YOUR_KEY"
```

**Cursor** (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "transcriptfetch": {
      "url": "https://transcriptfetch.com/mcp",
      "headers": { "Authorization": "Bearer tf_live_YOUR_KEY" }
    }
  }
}
```

**ChatGPT:** find TranscriptFetch in ChatGPT's app directory and add it in one click.

**Any stdio client**

```bash
npx mcp-remote https://transcriptfetch.com/mcp --header "Authorization: Bearer tf_live_YOUR_KEY"
```

## YouTube tools

| Tool | What it does |
|---|---|
| `get_transcript` | Transcript of a watch link, youtu.be link or 11-character ID, with timestamps |
| `search_videos` | Find videos by keyword, filtered by upload date, length or captions |
| `search_channels` | Find channels and playlists |
| `list_channel_videos` | A channel's videos, Shorts or live streams |
| `list_channel_playlists` | A channel's playlists and podcasts |
| `list_playlist_videos` | Every video in a playlist |

Then just ask:

> What does this channel say about pricing? youtube.com/@somecreator

The assistant lists the videos, pulls the transcripts and answers with quotes and timestamps.

## What it costs

- **Videos with captions:** 1 credit each. Most YouTube videos have them.
- **Videos without captions:** AI transcription, billed only when the transcript is delivered.
- **Failed fetches:** free.

[Pricing](https://transcriptfetch.com/pricing?utm_source=github&utm_medium=mcp&utm_campaign=youtube-transcript-mcp).

## More

- [TranscriptFetch](https://transcriptfetch.com/?utm_source=github&utm_medium=mcp&utm_campaign=youtube-transcript-mcp): the transcript API behind this server, for YouTube, TikTok and Instagram
- What it does, with setup for each client and example prompts: [YouTube MCP server](https://transcriptfetch.com/youtube-mcp-server?utm_source=github&utm_medium=mcp&utm_campaign=youtube-transcript-mcp)
- Full setup and tool reference: [transcriptfetch.com/docs/mcp/youtube](https://transcriptfetch.com/docs/mcp/youtube?utm_source=github&utm_medium=mcp&utm_campaign=youtube-transcript-mcp)
- The same server also reads TikTok and Instagram: [youtube-tiktok-instagram-transcript-mcp](https://github.com/TranscriptFetch/youtube-tiktok-instagram-transcript-mcp). See the [TikTok MCP server](https://transcriptfetch.com/tiktok-mcp-server?utm_source=github&utm_medium=mcp&utm_campaign=youtube-transcript-mcp) and [Instagram MCP server](https://transcriptfetch.com/instagram-mcp-server?utm_source=github&utm_medium=mcp&utm_campaign=youtube-transcript-mcp) pages
