# Claude Discord Assistant

A Discord assistant powered by [Claude Code](https://claude.ai/claude-code) + [Playwright MCP](https://github.com/anthropics/claude-code/blob/main/docs/mcp.md) that lets you monitor and interact with Discord through natural language commands via Telegram (or any chat interface).

No bots. No tokens. No API. Just Claude controlling a browser like a human would.

> **[Leia em Português](#-versão-em-português)**

## What it does

- **Read channels** — Summarizes messages from your priority channels
- **Read DMs** — Checks your direct messages for unread conversations
- **Check mentions** — Shows who mentioned you and where
- **Send files** — Uploads files to any DM or channel
- **Send messages** — Types and sends messages as you (Turing test approved)
- **Read threads** — Opens and summarizes thread discussions
- **Smart summaries** — Includes dates, filters by time of day, highlights action items

## How it works

```
You (Telegram) → Claude Code → Playwright MCP → Discord Web → Back to you
```

1. You send a natural language command via Telegram (e.g., "check my Discord")
2. Claude reads the instructions and config files
3. Playwright opens Discord in a real browser, logs in, navigates
4. Claude reads the page via accessibility snapshots (no hardcoded selectors)
5. Claude sends you a structured summary via Telegram

## Prerequisites

- [Claude Code](https://claude.ai/claude-code) with `--dangerously-skip-permissions` (or configure permissions manually)
- [Playwright MCP](https://github.com/anthropics/claude-code/blob/main/docs/mcp.md) configured
- [Telegram MCP plugin](https://github.com/anthropics/claude-code/blob/main/docs/mcp.md) (optional — you can use it from the terminal too)
- Gmail MCP (optional — for automatic email verification codes)

## Setup

1. **Clone this repo** into your Claude Code working directory:
   ```bash
   git clone https://github.com/gabrieImoreira/claude-discord-assistant.git
   cd claude-discord-assistant
   ```

2. **Configure credentials** — Copy the example env and fill in your Discord login:
   ```bash
   cp discord-bot/.env.example discord-bot/.env
   ```
   Edit `discord-bot/.env`:
   ```
   DISCORD_EMAIL=your-email@example.com
   DISCORD_PASSWORD=your-password
   ```

3. **Configure priority channels** — Edit `discord-bot/config.json` with your server ID and channel IDs:
   ```json
   {
     "server": "Your Server Name",
     "server_id": "YOUR_SERVER_ID",
     "priority_channels": {
       "high": [
         { "name": "general", "id": "CHANNEL_ID" }
       ]
     }
   }
   ```

   To get channel IDs: right-click a channel in Discord → "Copy Channel Link" → the last number in the URL is the channel ID.

4. **Start Claude Code** in this directory:
   ```bash
   claude --dangerously-skip-permissions
   ```

5. **Ask Claude** to check your Discord:
   ```
   check my Discord
   ```

## Commands

| Command | What it does |
|---------|-------------|
| "check my Discord" | Mentions + priority channels + DMs |
| "read my DMs" | Only direct messages |
| "read #channel-name" | Specific channel |
| "send [file] to [person]" | Upload a file to a DM or channel |
| "what's happening in [topic]?" | Reads channels related to a topic |
| "mentions on Discord" | Only mentions/notifications |
| "reply to [person]: [message]" | Send a message in a DM |
| "send in [channel]: [message]" | Send a message in a channel |

## How it navigates

- **Direct URL navigation**: `discord.com/channels/{server_id}/{channel_id}` — fastest and most reliable
- **Sidebar clicking**: For switching between channels already loaded — avoids full page reload
- **Accessibility snapshots**: Claude reads the page structure, not CSS selectors — resilient to Discord UI updates

## Key design decisions

- **No code to run** — Everything is orchestrated by Claude via Playwright MCP in real-time. The files are instructions, not executables.
- **No hardcoded selectors** — Uses accessibility tree (button names, textbox labels) so it survives Discord UI changes.
- **URL-based navigation** — Channel IDs in config.json enable direct navigation without scrolling the sidebar.
- **Date-aware summaries** — Morning: shows previous evening + today. Afternoon: today only.

## File structure

```
discord-bot/
  .env              # Discord credentials (gitignored)
  .env.example      # Template for credentials
  config.json       # Server, channels, contacts configuration
  INSTRUCTIONS.md   # Detailed step-by-step flows for Claude
  state/            # Browser session data (gitignored)
```

## Limitations

- **Session persistence**: Playwright MCP doesn't expose cookie/localStorage APIs, so Claude logs in fresh each session (~15s).
- **File uploads**: Playwright MCP restricts file access to the project directory. Files are temporarily copied in, uploaded, then cleaned up.
- **Virtualized sidebar**: Discord only renders visible channels. Channels deep in the sidebar need URL-based navigation.
- **No audio**: Can't listen to voice messages or voice channels.

## License

MIT

---

# Versão em Português

## O que é

Um assistente para Discord usando [Claude Code](https://claude.ai/claude-code) + [Playwright MCP](https://github.com/anthropics/claude-code/blob/main/docs/mcp.md). Você manda um comando por Telegram (ou terminal) e o Claude abre o Discord no navegador, lê suas mensagens e te manda um resumo.

Sem bot. Sem token. Sem API. O Claude controla o navegador como um humano faria.

## O que ele faz

- **Lê canais** — Resume mensagens dos seus canais prioritários
- **Lê DMs** — Checa mensagens diretas não lidas
- **Checa menções** — Mostra quem te mencionou e onde
- **Envia arquivos** — Faz upload de arquivos pra qualquer DM ou canal
- **Envia mensagens** — Digita e envia mensagens como se fosse você (aprovado no teste de Turing)
- **Lê threads** — Abre e resume discussões em threads
- **Resumos inteligentes** — Inclui datas, filtra por horário do dia, destaca ações pendentes

## Como funciona

```
Você (Telegram) → Claude Code → Playwright MCP → Discord Web → De volta pra você
```

1. Você manda um comando em linguagem natural pelo Telegram (ex: "checa meu Discord")
2. O Claude lê os arquivos de instruções e configuração
3. O Playwright abre o Discord num navegador real, faz login, navega
4. O Claude lê a página via snapshots de acessibilidade (sem seletores CSS hardcoded)
5. O Claude te manda um resumo estruturado pelo Telegram

## Pré-requisitos

- [Claude Code](https://claude.ai/claude-code) com `--dangerously-skip-permissions` (ou configure permissões manualmente)
- [Playwright MCP](https://github.com/anthropics/claude-code/blob/main/docs/mcp.md) configurado
- [Plugin Telegram MCP](https://github.com/anthropics/claude-code/blob/main/docs/mcp.md) (opcional — funciona pelo terminal também)
- Gmail MCP (opcional — pra códigos de verificação automáticos)

## Setup

1. **Clone o repo** no diretório do Claude Code:
   ```bash
   git clone https://github.com/gabrieImoreira/claude-discord-assistant.git
   cd claude-discord-assistant
   ```

2. **Configure as credenciais** — Copie o .env de exemplo:
   ```bash
   cp discord-bot/.env.example discord-bot/.env
   ```
   Edite `discord-bot/.env`:
   ```
   DISCORD_EMAIL=seu-email@exemplo.com
   DISCORD_PASSWORD=sua-senha
   ```

3. **Configure os canais prioritários** — Edite `discord-bot/config.json` com o ID do seu servidor e canais:
   ```json
   {
     "server": "Meu Servidor",
     "server_id": "ID_DO_SERVIDOR",
     "priority_channels": {
       "high": [
         { "name": "geral", "id": "ID_DO_CANAL" }
       ]
     }
   }
   ```

   Pra pegar os IDs: clique com botão direito no canal no Discord → "Copiar Link do Canal" → o último número na URL é o ID.

4. **Inicie o Claude Code** neste diretório:
   ```bash
   claude --dangerously-skip-permissions
   ```

5. **Peça pro Claude** checar seu Discord:
   ```
   checa meu Discord
   ```

## Comandos

| Comando | O que faz |
|---------|-----------|
| "checa meu Discord" | Menções + canais prioritários + DMs |
| "lê minhas DMs" | Só mensagens diretas |
| "lê o canal #nome" | Canal específico |
| "manda [arquivo] pro [pessoa]" | Upload de arquivo pra DM ou canal |
| "o que tá rolando em [assunto]?" | Lê canais relacionados ao assunto |
| "menções no Discord" | Só menções/notificações |
| "responde [pessoa]: [mensagem]" | Envia mensagem numa DM |
| "manda no [canal]: [mensagem]" | Envia mensagem num canal |

## Como ele navega

- **URL direta**: `discord.com/channels/{server_id}/{channel_id}` — mais rápido e confiável
- **Clique na sidebar**: Pra trocar entre canais já carregados — evita reload completo
- **Snapshots de acessibilidade**: O Claude lê a estrutura da página, não seletores CSS — resiste a mudanças na UI do Discord

## Decisões de design

- **Sem código pra rodar** — Tudo é orquestrado pelo Claude via Playwright MCP em tempo real. Os arquivos são instruções, não executáveis.
- **Sem seletores hardcoded** — Usa a árvore de acessibilidade (nomes de botões, labels de inputs) então sobrevive a atualizações do Discord.
- **Navegação por URL** — IDs dos canais no config.json permitem navegação direta sem rolar a sidebar.
- **Resumos com contexto temporal** — Manhã: mostra final do dia anterior + hoje. Tarde: só hoje.

## Limitações

- **Sessão**: O Playwright MCP não expõe cookies/localStorage, então o Claude faz login novo a cada sessão (~15s).
- **Upload de arquivos**: O Playwright MCP restringe acesso a arquivos ao diretório do projeto. Arquivos são copiados pra dentro, enviados e depois limpos.
- **Sidebar virtualizada**: O Discord só renderiza canais visíveis. Canais mais abaixo precisam de navegação por URL.
- **Sem áudio**: Não consegue ouvir mensagens de voz ou canais de voz.
