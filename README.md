# pi-telegram

> Telegram bridge extension for pi. Supports 1-on-1 DM and Group/Channel modes.

![pi-telegram screenshot](screenshot.png)

> Full pi build session: [View the session transcript](https://pi.dev/session/#14acfe07b7844c8abec55ed9fbddc17f), which captures the full pi session in which `pi-telegram` was originally built.

## Features

- **Two operating modes**: 1-on-1 Telegram DM, or a single authorized Group/Channel (mutually exclusive configuration).
- **Instant acknowledgement**: The bot immediately replies "Received, thinking..." (or "Received, queued and waiting.") so you know your message was received.
- **Live tool status**: The acknowledgement message is edited in place to show real-time progress (e.g., `🔧 Running: bash`), giving visibility into what pi is doing during long tool executions.
- **Message reactions**: Your original message gets a 👀 during processing, ✅ on success, or ❌ on error/abort — providing at-a-glance status without chat clutter.
- **Clean chat history**: On normal completion, the status message is automatically deleted so your chat history only contains clean questions and answers.
- **File handling**: Inbound images/files are downloaded and forwarded as image inputs; outbound files are sent via the `telegram_attach` tool.
- **Streaming previews** (DM mode): Assistant text streams back to Telegram as it's generated (via Telegram drafts or message edits). Group mode intentionally disables streaming previews to avoid edit-spam in shared chats.

## Install

From git:

```bash
pi install git:github.com/badlogic/pi-telegram
```

Or for a single run:

```bash
pi -e git:github.com/badlogic/pi-telegram
```

## Configure

### Telegram

1. Open [@BotFather](https://t.me/BotFather)
2. Run `/newbot`
3. Pick a name and username
4. Copy the bot token

### pi

Start pi, then run:

```bash
/telegram-setup
```

Paste the bot token when prompted. The wizard then asks whether to configure a team group chat id (leave empty for DM-only mode) and whether to show acknowledgements and reactions.

The extension stores config in:

```text
~/.pi/agent/telegram.json
```

## Connect a pi session

The Telegram bridge is session-local. Connect it only in the pi session that should own the bot:

```bash
/telegram-connect
```

To stop polling in the current session:

```bash
/telegram-disconnect
```

Check status:

```bash
/telegram-status
```

## Operating Modes

### 1-on-1 DM Mode (default)

After token setup and `/telegram-connect`:

1. Open the DM with your bot in Telegram
2. Send `/start`

The first DM user becomes the allowed Telegram user for the bridge. The extension only accepts messages from that user. This mode includes live streaming text previews as pi generates its reply.

### Group/Channel Mode

To connect a group or supergroup:

1. Add your bot to the target group
2. Run `/telegram-setup` and enter the group's chat id when prompted (group ids are negative numbers, e.g., `-4912995046`). You can find the id by sending a message in the group and checking the Telegram Bot API `getUpdates` response, or via bots like [@RawDataBot](https://t.me/RawDataBot).
3. The setup wizard clears the DM pairing to avoid mode confusion — DM and group modes are mutually exclusive in the current configuration.
4. In the group, the bot responds only to messages that `@mention` it (or `/start` to activate the group). All group members can send prompts, but only the bot owner (the `allowedUserId` set during setup) can use `stop` and `/compact`.

Group mode disables streaming previews to prevent the bot from continuously editing the same message in a shared chat. Instead, it relies on the instant acknowledgement message and live tool status to report progress.

## Usage

Chat with your bot in Telegram DMs (or the authorized group).

### Send text

Send any message in the bot DM or mention the bot in the group. It is forwarded into pi with a `[telegram]` prefix.

### Send images and files

Send images, albums, or files. The extension:
- downloads them to `~/.pi/agent/tmp/telegram`
- includes local file paths in the prompt
- forwards inbound images as image inputs to pi

### Ask for files back

If you ask pi for a file or generated artifact, pi calls the `telegram_attach` tool. The extension then sends those files with the next Telegram reply.

### Stop a run

In Telegram, send:

```text
stop
```

or:

```text
/stop
```

That aborts the active pi turn. The status message and your original message reaction will reflect the abort (❌).

### Queue follow-ups

If you send more Telegram messages while pi is busy, they are queued and processed in order.

## Commands

| Command | Description |
|---------|-------------|
| `/start` | Pair your account (DM) or activate group mode |
| `/status` | Show model, token usage, and context window info |
| `/compact` | Compact the conversation context (owner-only in groups) |
| `stop` / `/stop` | Abort the current pi turn |
| `/help` | Show usage instructions |

## Design Notes & Retrospective

The default Telegram bot UX felt like a "black hole" — after sending a message, there was no feedback confirming receipt, and typing indicators alone couldn't convey whether pi was stuck or making progress. The current acknowledgement and status system was designed with these principles:

- **Acknowledgement doubles as a status bubble**: A simple "received" message would pollute chat history. Instead, the acknowledgement message serves as a live progress indicator (edited in place to show tool names) and is automatically deleted on normal completion, preserving a clean question-and-answer history.
- **Abort/error messages are preserved**: Unlike normal completion, aborted or failed turns leave their status message in place so the reason for stopping is visible.
- **Group-safe feedback**: In shared chats, the only safe way to report progress without edit-spam is to edit the bot's own messages and use reactions — never broadcast notifications.

## Notes

- Only one pi session should be connected to the bot at a time
- Replies are sent as normal Telegram messages, not quote-replies
- Long replies are split below Telegram's 4096 character limit
- Outbound files are sent via `telegram_attach`

## License

MIT
