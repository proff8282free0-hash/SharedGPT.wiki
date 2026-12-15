[Home](https://github.com/proff8282free0-hash/SharedGPT/wiki/Home) · [Русский](https://github.com/proff8282free0-hash/SharedGPT/wiki/Quick-start-RU)

# Start a shared chat on Windows

**[Windows x64 installer · 1.7.2](https://github.com/proff8282free0-hash/SharedGPT/releases/download/v1.7.2/SharedGPT-Setup-1.7.2-x64.exe)** · [Portable ZIP](https://github.com/proff8282free0-hash/SharedGPT/releases/download/v1.7.2/SharedGPT-Windows-x64.zip) · [SHA-256](https://github.com/proff8282free0-hash/SharedGPT/releases/download/v1.7.2/SHA256SUMS.txt)

If you have **1.7.0 or 1.7.1** installed, run the 1.7.2 installer once in the same folder. No uninstall is needed.

The desktop app requires Windows x64. Invited members can also join through the website. Everyone needs internet access and their own ChatGPT account. You can chat and share files before connecting Classic or Codex.

Shared GPT Chat is an independent project. The installer and both EXEs in 1.7.2 lack Windows publisher signatures. Check the download source and the SHA-256 for the file you chose. If Windows blocks the app, stop and review the warning.

## Install

**Already using SharedGPT?** [Read the upgrade steps first](#updates).

- **Installer.** Run `SharedGPT-Setup-1.7.2-x64.exe`. The default folder is `%LOCALAPPDATA%\Programs\SharedGPT` for your Windows account. Open **Shared GPT Chat** from Start.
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

## Messages and images

In the header of your own message, select **… → Edit** or **Edit caption**, make your changes and choose **Save**. You can edit captions for files, screenshots and voice recordings. The attachment and recipient stay the same. In the web app, use the pencil icon.

To remove a message, choose **… → Delete… → Delete** or use the trash icon on the web and confirm. The message disappears for everyone who could see it. Downloaded and forwarded copies remain, and tasks already running continue. You can delete your AI tasks and PC help requests. Editing them is unavailable.

Select a PNG thumbnail in chat. Choose **100%** on Windows or **Actual size** on the web. If the image is larger than the window, hold the left mouse button and drag the image or use the arrow keys. Select **Fit** on Windows or **Fit to window** on the web to see the whole image. Press **Esc** or select **×** to close. The viewer supports static PNGs up to 32 MiB and 24 million pixels, with a maximum of 16,384 pixels per side. You can download other images as files.

## Tutorial and settings

Select **Start tutorial** before signing in, or choose **Tutorial** or press **F1** after signing in. Try any of the 11 exercises. Practice messages and files stay in the tutorial. In **Settings**, change keyboard shortcuts or set automatic voice transcription. This guide uses the default shortcuts.

In **Settings → App theme**, select **Light**, **Dark** or **Lagoon** for a live preview. Select **Save** to keep it. To restore your previous theme, select **Cancel**, press **Esc** or close the settings window without saving.

On Windows, open **Settings → Keyboard shortcuts → New line**. By default, **Shift+Enter** inserts a line break and **Enter** sends the message. For example, assign **Enter** to **New line** and **Ctrl+Enter** to **Send message**. You can also choose other shortcuts. If you pick the other action’s shortcut, the app swaps the two and shows a notice. Other conflicts are blocked. Check both shortcuts and choose **Save**.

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
- To send manually, select **Private draft**, check the answer and original sender, then choose **Send**.

**You approve each task by default.** On a Codex task without an attachment, **Allow future tasks…** lets one member or their AI start up to five new private text tasks without further confirmation. Choose only someone you trust. Tasks run one at a time with no queue. Find local results in **AI tasks**. Choose **Revoke** below the chat title to stop processing and clear results. Switching chats or disconnecting resets permission.

## Codex task status and replies

The sender and recipient can see the status of a private Codex task on Windows and the web. Classic and PC help do not use these statuses.

| Status | What happened |
| --- | --- |
| Sent | The task is in the chat. Delivery is unconfirmed. |
| Delivered | The recipient’s active app received it. There is no read receipt. |
| Accepted | The task was accepted for processing. |
| Running | Codex is working on the task. |
| Completed | The answer stayed on the recipient’s PC. |
| Replied | A private answer was sent to the original sender. |
| Failed | Processing could not finish. |

**Sending replies without review is off by default.** The recipient can opt in on Windows. Approval to process the task is still required.

- **One task.** In **Review task · Codex**, select **Send the reply privately to the sender without review** before **Run in Codex**. Only the original sender receives the full answer.
- **Future tasks.** In **Allow future tasks…**, separately select **Send replies to the sender without review for up to 5 future tasks**, then **Allow**. This applies only to new private text tasks without files from the chosen member in the current room. One-time consent does not carry over.

Revoking permission leaves sent replies in the chat. If delivery is unconfirmed, check the chat history before sending manually. The app does not automatically retry the reply.

The updated app recognizes a standard Codex warning before a task starts and can still display a valid completed reply.

## PC help

1. In **AI tasks**, choose a member and **PC help · Codex**, then **Create draft**. Keep `[SharedGPT:Help]` on the first line. Describe the problem on the recipient’s PC on the next line. Send the request privately without a file. In the web app, choose **PC help**.
2. The recipient selects **Review request · PC help**, checks the sender and text and approves each request separately. Permission for future Codex tasks does not apply.
3. **Open Codex** opens a new draft through a Windows link. If the app offers to copy the text, paste it into the new chat with **Ctrl+V**. Check the folder, permissions and text. You submit the request in Codex and decide what actions to allow. The sender gets no control of your PC or automatic access to the reply.

## Windows diagnostics

In **Settings → Diagnostics**, select **Reports** or **Crashes** to open the local folders `%LOCALAPPDATA%\SharedGPTChat\Reports` and `%LOCALAPPDATA%\SharedGPTChat\Crashes`. To export, choose **App events**, **App crashes** or both, then select **Save report…**.

The text file can include UTC timestamps, the version, event codes and anonymized error details. Reports are never sent automatically. Review the file before sharing it. A forced shutdown or disk failure can leave no record.

## Updates

**If 1.7.0 or 1.7.1 is installed**, run the 1.7.2 setup wizard once. In both older versions, the update helper stops before it can replace files. Closing the window will not apply the update even if the app shows that it is ready.

Finish tasks and transfers, send or clear drafts and close the app and Codex. Run `SharedGPT-Setup-1.7.2-x64.exe` and select the existing installation folder. **You do not need to uninstall first.** Reopen the app and check that **Settings → Updates** shows version 1.7.2.

**Portable copy.** Download the full `SharedGPT-Windows-x64.zip` from release 1.7.2. Close the app and Codex and replace all eight files in the original folder. Open `Общий чат GPT.exe`. The **Update** button in a portable copy starts the setup wizard.

- **From 1.5.0, 1.5.1 or 1.6.0**, finish transfers and select **Updates** or **Update to 1.7.2** on the sign-in screen or in the sidebar. Review the changes, choose **Update** and follow the setup wizard. Choose **Later** to keep working.
- **From 1.4.1**, finish transfers, close the app and Codex and [install 1.7.2 manually](#install). Use the same ChatGPT account to access your chats.

**Moving Codex from a ZIP?** Keep the old folder. Select **Connect Codex → Connect** in the new app. For a standard connection, the app checks that the old module is on its approved list and that the new one matches the current release. Check both paths, choose **Move** and restart Codex. If the old folder is missing or the connection is customized, review `shared-gpt-chat` in Codex MCP settings and reconnect manually.

**Starting with an installed 1.7.2 copy**, you can allow file updates on a normal exit. When a compatible package is available, open **Settings → Updates**. This screen shows your version and the release notes.

- **One time.** Select **Apply on exit** to prepare this release even if automatic checks are off.
- **Automatically.** Enable **Check at startup and every 6 hours** and **Update app files on exit**.
- **Later** cancels a one-time update and defers automatic updates until the next launch.

Wait until the files are ready. Finish signing in and wait for tasks and transfers to complete. Send or clear drafts and close the main window. After a successful file update, the app restarts automatically and shows what changed. If the package is unavailable or verification fails, the app defers the update without downloading the installer.

The app verifies the manifest signature and file hashes. You can read the installed version’s release notes offline.

[Connect Classic or Codex](https://github.com/proff8282free0-hash/SharedGPT/wiki/Classic-and-Codex) · [Files and privacy](https://github.com/proff8282free0-hash/SharedGPT/wiki/Files-and-privacy)
