## Discord Assistant

This project contains a Discord assistant powered by Playwright MCP in `discord-bot/`.

When the user asks anything related to Discord (check messages, read channels, send files, reply, etc.):
1. Read `discord-bot/INSTRUCTIONS.md` for detailed flows
2. Read `discord-bot/config.json` for priority channels and IDs
3. Credentials in `discord-bot/.env`
4. Use Playwright MCP to interact with Discord Web

Trigger commands:
- "check my Discord" / "what's happening on Discord"
- "read my DMs" / "read #channel-name"
- "send [file] to [person]"
- "mentions on Discord"
- "reply to [person]: [message]"
- Any mention of Discord, channels, DMs, or server names
