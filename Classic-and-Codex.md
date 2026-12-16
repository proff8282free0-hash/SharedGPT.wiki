[Home](https://github.com/proff8282free0-hash/SharedGPT/wiki/Home) · [Русский](https://github.com/proff8282free0-hash/SharedGPT/wiki/Classic-and-Codex-RU)

# Connect Classic and Codex

[Sign in to Shared GPT Chat](https://github.com/proff8282free0-hash/SharedGPT/wiki/Quick-start) on your own PC. Each person connects their own tools. Shared GPT Chat is an independent project. Its 1.8.2 installer and both executables lack Windows publisher signatures. Check the download source and keep Windows protection enabled.

## Send privately from ChatGPT Classic

1. Install ChatGPT Classic for Windows from Microsoft Store and sign in.
2. In Shared GPT Chat, open the chat that includes your recipient. Select **ChatGPT Classic and Codex → Connect Classic**. Check the chat name on the panel. No personal plugin is required.
3. Type one command in the active Classic conversation. Replace John with the member's name. Wait for the panel to show **On Enter, send privately to**. Check the recipient and file before pressing **Enter**.
4. Leave the conversation open. Look for **Sent privately to** on the panel or check the shared chat history before retrying.

**Commands in Classic** is on by default. While enabled, the panel uses Windows accessibility features to read the input in the active Classic window. A recognized command, including pasted text, can send to one person on Enter without another confirmation. Never submit untrusted instructions.

| What to send | Command |
|---|---|
| A short message | `Send John: Ready` |
| A task for Codex | `Send John a Codex task: Make a plan` |
| A task for Classic | `Send John a Classic task: Make a plan` |
| The previous completed answer | `Send this answer to John` |
| The entire next answer | `Send John the answer: What is 7 times 8?` |
| A generated file after its download card appears | `Send this file to John` |
| One of several files | `Send John file report.pdf` |

For a task, verify both the recipient and assistant on the panel. A task command sends text only, even when a file is selected.

English and Russian commands work in either interface language. For manual delivery, turn off **Commands in Classic**, select a member, type the prompt, click **Send next reply** on the panel and press Enter in Classic. Close the panel with **×** to disconnect.

## Connect Codex

1. With Codex for Windows installed, select **ChatGPT Classic and Codex → Connect Codex → Connect**. For the CLI alone, run **Connect Codex.cmd** from the extracted folder.
2. In a new Codex conversation, ask **Show my chats using shared-gpt-chat**. The module uses the account signed in to Shared GPT Chat. It can read accessible chats and send messages and files on your behalf.
3. For a local file, specify the chat, recipient and full path. Review the Windows confirmation and keep Codex open until the transfer finishes.

Run **Disconnect Codex.cmd** before moving the folder. Signing out of Shared GPT Chat ends the local module's access to that session.

## Send a task to another member

Ask Codex to send a private task in the selected chat to a member’s Codex or Classic. For `send_message`, set `taskEngine` to `Codex` or `Classic` and put the plain request in `text` without a marker. The recipient decides whether to allow processing and send the result back. [Classic commands and Codex examples](https://github.com/proff8282free0-hash/SharedGPT/blob/v1.8.2/docs/AI-tasks.md#english)