# Discord Assistant - Instructions for Claude

## Principles
- Navigate via accessibility snapshots (browser_snapshot), NEVER hardcode CSS selectors
- Credentials in .env (DISCORD_EMAIL, DISCORD_PASSWORD)
- Priority channels in config.json (with channel IDs for direct navigation)
- If Discord asks for email verification → use Gmail MCP
- Playwright MCP only allows file uploads from within the project → copy first, delete after
- NAVIGATE BY DIRECT URL: discord.com/channels/{server_id}/{channel_id} — much more reliable than scrolling the sidebar

## Discord Web Reference
- Login: email + password works directly
- Email input: textbox "Email or Phone Number" (or localized equivalent)
- Password input: textbox "Password"
- Login button: button "Log In"
- After login: URL changes to discord.com/channels/@me
- Server sidebar: navigation "Servers sidebar"
- DMs: navigation "Private channels" → list "Direct Messages"
- Upload: button "More message options" → menuitem "Upload a File"
- Send message: textbox "Message @Username" + Enter

## Flow 1: Login

1. Navigate to discord.com/channels/@me
2. Wait for load and check if logged in (presence of server sidebar or "Direct Messages")
3. If NOT logged in:
   a. Navigate to discord.com/login
   b. Read credentials from .env
   c. Fill email via browser_type
   d. Fill password via browser_type
   e. Click the login button
   f. If email verification is requested:
      - Wait ~10s
      - Use Gmail MCP (gmail_search_messages) to find recent Discord email
      - Read the verification code
      - Fill it in Discord
   g. Wait for "Direct Messages" to appear (browser_wait_for)

NOTE: Persistent sessions are not possible via Playwright MCP (httpOnly cookies, isolated localStorage).
Login is fast (~15s) so re-doing it each session is acceptable.

## Flow 2: Check Mentions

1. Ensure login (Flow 1)
2. Navigate to the server
3. Check mention badge on server (e.g., "24 mentions, ServerName")
4. Use the "Inbox" button at the top to see recent mentions
5. Summarize mentions and send via Telegram

## Flow 3: Read Priority Channels

1. Ensure login (Flow 1)
2. Read config.json for channel list with IDs
3. For each priority channel, NAVIGATE BY DIRECT URL:
   `browser_navigate → https://discord.com/channels/{server_id}/{channel_id}`
4. Wait for channel to load (browser_wait_for with channel name)
5. Read messages via snapshot (extract articles with author, time and content)
6. Filter by date (see Summary Rules)
7. When switching between channels in the SAME server: try clicking sidebar first (faster).
   If channel is not visible in sidebar, use direct URL.
8. Send summary via Telegram

### Reading Threads
Threads appear as sub-items in the sidebar below the parent channel.
- To open: click the thread button in the sidebar (e.g., "Thread Name (topic)")
- If not visible in sidebar: open parent channel first, threads appear as buttons in chat
  (e.g., "Topic Thread Name 32 messages ›")

## Flow 4: Read DMs

1. Ensure login (Flow 1)
2. Navigate to discord.com/channels/@me
3. Use snapshot to list conversations in sidebar
4. Identify conversations with new messages (numeric badge or "X unread message")
5. For each new conversation:
   a. Click the conversation in sidebar
   b. Read latest messages via snapshot
   c. Note content
6. Send summary via Telegram

## Flow 5: Send File

1. Ensure login (Flow 1)
2. Receive from user: file path + recipient
3. Locate the file (direct path or search with Glob)
4. IMPORTANT: Playwright MCP only allows file uploads from within the project.
   - Copy the file to discord-bot/ before upload:
     `cp /source/path discord-bot/temp-upload-file`
   - After sending, delete the copy: `rm discord-bot/temp-upload-file`
5. Navigate to the recipient's conversation/channel
6. Click "More message options" (+ button)
7. Click "Upload a File"
8. IMMEDIATELY use browser_file_upload with the path INSIDE the project (file chooser closes fast)
9. Press Enter to send
10. Clean up temporary file
11. Confirm via Telegram

## Flow 6: Send Messages

1. Ensure login (Flow 1)
2. Receive from user: message + recipient (DM or channel)
3. Navigate to the conversation/channel:
   - DM: click conversation in discord.com/channels/@me
   - Channel: navigate by direct URL
4. Click the message textbox (e.g., textbox "Message @Username" or "Message #channel")
5. Type the message via browser_type
6. Press Enter to send
7. Confirm via Telegram

### Response mode:
- If user says EXACTLY what to write → send directly
- If asks to "reply" without specific text → suggest a response and wait for approval
- When sending messages as the user → simulate their natural language style

## Summary Rules

- ALWAYS include dates and times in reported messages
- Format: "03/20 14:49 - John Doe: message"
- If it's the START OF THE DAY (morning): include previous evening + today
- If it's MID or END OF DAY: only today's messages
- Group by channel
- At the end, include "PENDING ACTIONS" section with items needing attention

### Summary Template:

```
DISCORD - Summary [date] [time]

#channel-1 (high priority):
- mm/dd HH:MM - Author: message
- mm/dd HH:MM - Author: message

#channel-2 (high priority):
- mm/dd HH:MM - Author: message

DMs:
- Person: [conversation summary]

PENDING ACTIONS:
1. [action needing response/attention]
2. [deadline or due date]
```

## Commands

| Command | Flow |
|---------|------|
| "check my Discord" | Flow 2 + 3 + 4 |
| "read my DMs" | Flow 4 |
| "read #channel-name" | Flow 3 (specific channel) |
| "send [file] to [person]" | Flow 5 |
| "what's happening in [topic]?" | Flow 3 (topic channels + threads) |
| "Discord mentions" | Flow 2 |
| "reply to [person]: [message]" | Flow 6 |
| "send in [channel]: [message]" | Flow 6 |

## Navigation Optimizations

- BETWEEN CHANNELS IN SAME SERVER: after first channel loads via URL, try clicking next channels via sidebar (avoids full reload)
- IF SIDEBAR DOESN'T SHOW THE CHANNEL: use direct URL (some categories may be outside initial viewport)
- DMs: navigate to @me and click conversations in sidebar (all visible)
- FIRST ACCESS OF SESSION: always use direct URL for first channel (needs to load the server)
