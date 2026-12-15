[Home](https://github.com/proff8282free0-hash/SharedGPT/wiki/Home) · [Русский](https://github.com/proff8282free0-hash/SharedGPT/wiki/Quick-start-RU)

# Start a shared chat on Windows

**[Windows x64 installer · 1.6.0](https://github.com/proff8282free0-hash/SharedGPT/releases/download/v1.6.0/SharedGPT-Setup-1.6.0-x64.exe)** · [Portable ZIP](https://github.com/proff8282free0-hash/SharedGPT/releases/download/v1.6.0/SharedGPT-Windows-x64.zip) · [SHA-256](https://github.com/proff8282free0-hash/SharedGPT/releases/download/v1.6.0/SHA256SUMS.txt)

The desktop app requires Windows x64. Invited members can also join through the website. Everyone needs internet access and their own ChatGPT account. You can chat and share files before connecting Classic or Codex.

Shared GPT Chat is an independent project. The installer and both EXEs in 1.6.0 lack Windows publisher signatures. Check the download source and the SHA-256 for the file you chose. If Windows blocks the app, stop and review the warning.

## Install

**Already using SharedGPT?** [Read the upgrade steps first](#updates).

- **Installer.** Run `SharedGPT-Setup-1.6.0-x64.exe`. The default folder is `%LOCALAPPDATA%\Programs\SharedGPT` for your Windows account. Open **Shared GPT Chat** from Start.
- **Portable ZIP.** Extract all eight files into one permanent folder and open `Общий чат GPT.exe`. The filename is the same in both languages.

## Sign in

1. If the interface is in Russian, choose **English**. Select **Sign in with ChatGPT**.
2. In the browser, sign in and choose **Get code**.
3. Paste the 10-character code into the Windows app and select **Continue**. This private code expires in three minutes.

## Invite people

Select **New chat**, enter a name and choose **Create chat**. Open **Invite → Create code → Copy code**. Send this 16-character code privately to the people you want to invite.

The invitation works for multiple people for seven days. Anyone who signs in with it can join and read the shared history. The owner can choose **Invite → Revoke invitation** to stop new joins with that code. Creating another code also replaces the old one. Existing members keep access.

## Join someone else's chat

Select **Join with a code**, enter the 16 characters and choose **Check code**. Hyphens are optional. Check the chat name before selecting **Join chat**. Members will see your ChatGPT display name.

Before your first message, check the recipient. **Everyone in this chat** sends to the group. Select a member for private delivery.

To attach a screenshot, copy it and press **Ctrl+V** in the message box or select **Paste**. Review the PNG preview. Add a caption and choose **Send**, or select **×** to remove it.

## Tutorial and settings

Select **Start tutorial** before signing in, or choose **Tutorial** or press **F1** after signing in. Try any of the 11 exercises. Practice messages and files stay in the tutorial. In **Settings**, choose a theme, change keyboard shortcuts or set automatic voice transcription. This guide uses the default shortcuts.

In a room, choose **Manage chat** to see your permissions. The owner can change the name and background, add up to 24 emoji, set permissions for everyone or specific members and delete the chat. Deletion requires the exact name and permanently removes everyone’s access.

## Voice messages

1. Choose a recipient. You need permission to send files and a draft with no attachment. Select the microphone or press **Ctrl+Shift+R**, then choose **Start recording**.
2. Select **Stop recording** or wait for the two-minute limit. Choose **Play** to listen. Type a caption or choose **Download and transcribe**. The first download includes whisper.cpp and a Whisper model (about 66 MiB). Transcription runs on your PC and requires Microsoft Visual C++ Redistributable v14 (x64).
3. Edit the text and choose **Add to draft**. Check the recipient, then select **Send** to share the WAV and text together.

## AI tasks

**Send a task.** In **AI tasks**, choose a member and their Codex or Classic, then **Create draft**. Keep the first line and start your request on the next line. Send it privately. One UTF-8 TXT, MD, JSON or CSV file up to **32 KiB** is optional. Regular file transfers support **4 GiB**. In the [web app](https://obshchiy-chat-gpt.gleamingorbit12.chatgpt.site/), select a member and **Task for Codex** or **Task for Classic**.

**Receive a task on Windows.** Open **AI tasks** and connect Codex or Classic for the current chat. Choose **Review task** and check the sender, text and attachment before approving.

- **Run in Codex** sends the task and attachment text to the cloud model using your quota. You need a compatible, signed-in Codex installation. If the restricted mode check fails, the task will not run.
- **Copy and open Classic** pauses automatic commands. Paste into a new Classic chat, review and submit the request, then copy the answer into **Classic reply**.
- Choose **Private draft**, check the answer and original sender, then choose **Send**.

**You approve each task by default.** On a Codex task without an attachment, **Allow future tasks…** lets one member or their AI start up to five new private text tasks without further confirmation. Choose only someone you trust. Tasks run one at a time with no queue. Find results in **AI tasks**. Choose **Revoke** below the chat title to stop processing and clear results. Switching chats or disconnecting resets permission.

## Updates

- **From 1.5.0 or 1.5.1**, finish transfers and select **Updates** or **Update to 1.6.0** on the sign-in screen or in the sidebar. Review the changes, choose **Update** and follow the setup wizard. Choose **Later** to keep working.
- **From 1.4.1**, finish transfers, close the app and Codex and [install 1.6.0 manually](#install). Use the same ChatGPT account to access your chats.
- **To stay portable**, download the new ZIP manually. Close the app and Codex and replace all eight files in the original folder. **Update** starts the installer even in a ZIP copy.

**Moving Codex from a ZIP?** Keep the old folder. Select **Connect Codex → Connect** in the new app. For a standard connection with identical, verified modules, check both paths, choose **Move** when offered and restart Codex. If the old folder is missing or the connection is customized, review `shared-gpt-chat` in Codex MCP settings and reconnect manually.

In **Updates · 1.6.0**, you can read the installed version’s release notes offline or turn off automatic checks at startup and every six hours. **Update** verifies signed release information and the installer’s SHA-256 before opening setup.

[Connect Classic or Codex](https://github.com/proff8282free0-hash/SharedGPT/wiki/Classic-and-Codex) · [Files and privacy](https://github.com/proff8282free0-hash/SharedGPT/wiki/Files-and-privacy)
