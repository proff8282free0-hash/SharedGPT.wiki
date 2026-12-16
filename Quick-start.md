[Home](https://github.com/proff8282free0-hash/SharedGPT/wiki/Home) · [Русский](https://github.com/proff8282free0-hash/SharedGPT/wiki/Quick-start-RU)

# Start a shared chat on Windows

**[Windows x64 installer · 1.8.2](https://github.com/proff8282free0-hash/SharedGPT/releases/download/v1.8.2/SharedGPT-Setup-1.8.2-x64.exe)** · [Portable ZIP](https://github.com/proff8282free0-hash/SharedGPT/releases/download/v1.8.2/SharedGPT-Windows-x64.zip) · [SHA-256](https://github.com/proff8282free0-hash/SharedGPT/releases/download/v1.8.2/SHA256SUMS.txt)

Already on **1.7.2, 1.8.0 or 1.8.1**? Choose **Settings → Updates → Apply on exit** in the installed app. For **1.7.0 or 1.7.1**, run the 1.8.2 installer once in the same folder.

The desktop app requires Windows x64. Invited members can also join through the website. Everyone needs internet access and their own ChatGPT account. You can chat and share files before connecting Classic or Codex.

Shared GPT Chat is an independent project. The installer and both EXEs in 1.8.2 lack Windows publisher signatures. Check the download source and the SHA-256 for the file you chose. If Windows blocks the app, stop and review the warning.

## Install

**Already using SharedGPT?** [Read the upgrade steps first](#updates).

- **Installer.** Run `SharedGPT-Setup-1.8.2-x64.exe`. The default folder is `%LOCALAPPDATA%\Programs\SharedGPT` for your Windows account. Open **Shared GPT Chat** from Start.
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

On Windows, drag one file from File Explorer into the chat. Check the recipient in the preview. The file goes into the draft without changing the text or recipient. Upload starts when you select **Send**. Regular messages support files up to **4 GiB**.

To attach a screenshot, copy it and press **Ctrl+V** in the message box or select **Paste**. Review the PNG preview. Add a caption and choose **Send**, or select **×** to remove it.

## Messages and images

In the header of your own message, select **… → Edit** or **Edit caption**, make your changes and choose **Save**. You can edit captions for files, screenshots and voice recordings. The attachment and recipient stay the same. In the web app, use the pencil icon.

To remove a message, choose **… → Delete… → Delete** or use the trash icon on the web and confirm. The message disappears for everyone who could see it. Downloaded and forwarded copies remain, and tasks already running continue. You can delete your AI tasks and PC help requests. Editing them is unavailable.

Select a PNG thumbnail in chat. Choose **100%** on Windows or **Actual size** on the web. If the image is larger than the window, hold the left mouse button and drag the image or use the arrow keys. Select **Fit** on Windows or **Fit to window** on the web to see the whole image. Press **Esc** or select **×** to close. The viewer supports static PNGs up to 32 MiB and 24 million pixels, with a maximum of 16,384 pixels per side. You can download other images as files.

## Tutorial and settings

Select **Start tutorial** before signing in or **Tutorial** after signing in. The default shortcut is **F1**. Pop-up tips point to the available buttons with arrows. To explore the chat tools, open a chat and start the tutorial again.

Use **Next** and **Back** or the → and ← keys to move through the tips. Select **Exercises** to try any of the 11 practice tasks. The tutorial sends nothing. Press **Esc** to close it.

In **Settings**, change keyboard shortcuts or set automatic voice transcription. This guide uses the default shortcuts.

In **Settings → App theme**, select **Light**, **Dark** or **Lagoon** for a live preview. Select **Save** to keep it. To restore your previous theme, select **Cancel**, press **Esc** or close the settings window without saving.

On Windows, open **Settings → Keyboard shortcuts → New line**. By default, **Shift+Enter** inserts a line break and **Enter** sends the message. For example, assign **Enter** to **New line** and **Ctrl+Enter** to **Send message**. You can also choose other shortcuts. If you pick the other action’s shortcut, the app swaps the two and shows a notice. Other conflicts are blocked. Check both shortcuts and choose **Save**.

In a room, choose **Manage chat** to see your permissions. The owner can change the name, add up to 24 emoji, set permissions for everyone or specific members and delete the chat. Deletion requires the exact name and permanently removes everyone’s access.

## Chat backgrounds

In the Windows app, each member can choose a personal background. Choose **Background** in the chat header. Select one of eight pictures or five solid colors to preview it in the conversation. Choose **Save** to keep your choice for this chat on this PC. Only you see it. Select **Cancel**, press **Esc** or close the window to undo the preview.

The owner can open **Manage chat → Appearance → Shared background** and choose the default background or one of four pictures. Members see the change only after the owner selects **Save**. Personal backgrounds take priority. To follow the owner’s choice again, select **Background → Use chat background → Save**.

The shared pictures are Ocean, Forest, Sunset and Lavender. Personal choices also include Aurora, Space, Garden and On the road. Older versions show a solid color in place of a shared picture.

## Voice messages

1. Choose a recipient. You need permission to send files and a draft with no attachment. Select the microphone or press **Ctrl+Shift+R**, then choose **Start recording**.
2. Select **Stop recording** or wait for the automatic stop at five minutes (5:00). Choose **Play** to listen. Type a caption or choose **Download and transcribe**. The first download includes whisper.cpp and a Whisper model (about 66 MiB). Transcription runs on your PC and requires Microsoft Visual C++ Redistributable v14 (x64).
3. Edit the text and choose **Add to draft**. Check the recipient, then select **Send** to share the WAV and text together.

Playing recordings longer than 2:00 in the chat requires version 1.8.1 or later. On earlier versions, download the WAV and open it in an audio player.

## AI tasks

Open **AI tasks** in the chat header. Select **Tutorial** in that window or press **F1** (the default shortcut). Arrows point to the controls for receiving and sending tasks. Use **Next** and **Back** or the → and ← keys. Press **Esc** at any time or choose **Return** on the last step. The task window stays open with your selections intact. The tutorial sends nothing.

In 1.8.2 you can send a task from Codex or the Classic panel to another member’s assistant. In Classic, try `Send @ivan a Codex task: Make a plan`. Check the recipient and assistant on the panel before pressing **Enter**. [Classic commands and Codex examples](https://github.com/proff8282free0-hash/SharedGPT/blob/v1.8.2/docs/AI-tasks.md#english)

**Send a task.** You can send a task without connecting your own assistant. Under **Task for a member**, choose the recipient in **To**. Select Codex or Classic in **Assistant or task type**, then choose **Create draft**. Keep the first line and start your request on the next line. Send it privately. One UTF-8 TXT, MD, JSON or CSV file up to **32 KiB** is optional. Regular file transfers support **4 GiB**. In the [web app](https://obshchiy-chat-gpt.gleamingorbit12.chatgpt.site/), select a member and **Task for Codex** or **Task for Classic**.

To receive tasks in this chat, go to **My assistants** and choose **Connect Codex** or **Connect Classic**. Choose **Review task** and check the sender, text and attachment before approving.

- **Run in Codex** sends the task and attachment text to the cloud model using your quota. You need a compatible, signed-in Codex installation. If the restricted mode check fails, the task will not run.
- Each Classic task needs approval. Remove any file selected on the panel. Select **Copy and open Classic**. Open a new empty chat without plugins. Wait for the panel prompt, paste the entire request with **Ctrl+V** and press **Enter**. Keep the conversation open while Classic responds. The app picks up the reply to that request.
- With automatic replies off, review the result, edit it if needed and select **Send to author**. You can also keep the reply private.

**You approve each task by default.** On a Codex task without an attachment, **Allow future tasks…** lets one member or their AI start up to five new private text tasks without further confirmation. Choose only someone you trust. Tasks run one at a time with no queue. Find local results in **AI tasks**. Choose **Revoke** below the chat title to stop processing and clear results. Switching chats or disconnecting resets permission.

<a id="codex-task-status-and-replies"></a>

## Task status and replies

The sender and recipient can see the status of a private Codex or Classic task on Windows and the web. PC help requests have no task status.

| Status | What happened |
| --- | --- |
| Sent | The task is in the chat. Delivery is unconfirmed. |
| Delivered | The recipient’s active app received it. There is no read receipt. |
| Accepted | The task was accepted for processing. |
| Running | The assistant is working on the task. |
| Completed | The answer stayed on the recipient’s PC. |
| Replied | A private answer was sent to the original sender. |
| Failed | Processing could not finish. |

**Sending replies without review is off by default.** The recipient can opt in on Windows. Approval to process the task is still required.

- **One task.** Before running Codex or Classic, select **Send the reply privately to the sender without review**. Only the original sender receives the reply.
- **Future Codex tasks.** In **Allow future tasks…**, separately select **Send replies to the sender without review for up to 5 future tasks**, then **Allow**. This applies only to new private text tasks without files from the chosen member in the current room. One-time consent does not carry over.

Revoking permission leaves sent replies in the chat. If delivery is unconfirmed, check the chat history before sending manually. The app does not automatically retry the reply.

The updated app recognizes a standard Codex warning before a task starts and can still display a valid completed reply.

## PC help

1. In **AI tasks**, choose the member in **To** and select **PC help · Codex** in **Assistant or task type**. Choose **Create draft**. Keep `[SharedGPT:Help]` on the first line. Describe the problem on the recipient’s PC on the next line. Send the request privately without a file. In the web app, choose **PC help**.
2. The recipient selects **Review request · PC help**, checks the sender and text and approves each request separately. Permission for future Codex tasks does not apply.
3. **Open Codex** opens a new draft through a Windows link. If the app offers to copy the text, paste it into the new chat with **Ctrl+V**. Check the folder, permissions and text. You submit the request in Codex and decide what actions to allow. The sender gets no control of your PC or automatic access to the reply.

## Windows diagnostics

In **Settings → Diagnostics**, select **Reports** or **Crashes** to open the local folders `%LOCALAPPDATA%\SharedGPTChat\Reports` and `%LOCALAPPDATA%\SharedGPTChat\Crashes`. To export, choose **App events**, **App crashes** or both, then select **Save report…**.

The **Reports** folder contains task events, including review and reply delivery. The text export includes UTC timestamps, the version and event codes. For some errors, it includes a category, HRESULT and method numbers without exception messages or chat text. Reports are never sent automatically. Review the file before sharing it. A forced shutdown or disk failure can leave no record.

## Updates

In an installed copy of 1.7.2, 1.8.0 or 1.8.1, open **Settings → Updates**. Review the version and release notes, then select **Apply on exit** for 1.8.2. Wait for the files to be ready. Finish signing in, let tasks and transfers finish, send or clear drafts and close the main window. After a successful update, the app restarts and shows what changed.

Version 1.8.2 includes an updated Codex module. If the file is in use, close Codex, retry the update and reopen Codex after installation.

If 1.7.0 or 1.7.1 is installed, close the app and Codex. Run `SharedGPT-Setup-1.8.2-x64.exe` in the same installation folder. You do not need to uninstall first. In these two versions, closing the window cannot apply an update even if it is ready.

**Portable copy.** Download the full `SharedGPT-Windows-x64.zip` from release 1.8.2. Close the app and Codex and replace all eight files in the original folder. Open `Общий чат GPT.exe`. The **Update** button in a portable copy starts the setup wizard.

- **From 1.5.0, 1.5.1 or 1.6.0**, finish transfers and select **Updates** or **Update to 1.8.2** on the sign-in screen or in the sidebar. Review the changes, choose **Update** and follow the setup wizard. Choose **Later** to keep working.
- **From 1.4.1**, finish transfers, close the app and Codex and [install 1.8.2 manually](#install). Use the same ChatGPT account to access your chats.

**Moving Codex from a ZIP?** Keep the old folder. Select **Connect Codex → Connect** in the new app. For a standard connection, the app checks that the old module is on its approved list and that the new one matches the current release. Check both paths, choose **Move** and restart Codex. If the old folder is missing or the connection is customized, review `shared-gpt-chat` in Codex MCP settings and reconnect manually.

In the installed app, **Settings → Updates** lets you choose how to update.

- **One time.** Select **Apply on exit** to prepare this release even if automatic checks are off.
- **Automatically.** Enable **Check at startup and every 6 hours** and **Update app files on exit**.
- **Later** cancels a one-time update and defers automatic updates until the next launch.

If the package is unavailable or verification fails, the app defers the update without downloading the installer.

The app verifies the manifest signature and file hashes. You can read the installed version’s release notes offline.

[Connect Classic or Codex](https://github.com/proff8282free0-hash/SharedGPT/wiki/Classic-and-Codex) · [Files and privacy](https://github.com/proff8282free0-hash/SharedGPT/wiki/Files-and-privacy)