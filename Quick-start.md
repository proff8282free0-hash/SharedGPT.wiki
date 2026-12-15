[Home](https://github.com/proff8282free0-hash/SharedGPT/wiki/Home) · [Русский](https://github.com/proff8282free0-hash/SharedGPT/wiki/Quick-start-RU)

# Start a shared chat on Windows

**[Windows x64 installer · 1.5.0](https://github.com/proff8282free0-hash/SharedGPT/releases/download/v1.5.0/SharedGPT-Setup-1.5.0-x64.exe)** · [Portable ZIP](https://github.com/proff8282free0-hash/SharedGPT/releases/download/v1.5.0/SharedGPT-Windows-x64.zip) · [SHA-256](https://github.com/proff8282free0-hash/SharedGPT/releases/download/v1.5.0/SHA256SUMS.txt)

Each member needs Windows x64, internet access and their own ChatGPT account. You can chat and share files before connecting Classic or Codex.

Shared GPT Chat is an independent project. The installer and both EXEs in 1.5.0 lack Windows publisher signatures. Check the download source and the SHA-256 for the file you chose. If Windows blocks the app, stop and review the warning.

## Install

**Already using 1.4.1?** [Read the upgrade steps first](#updates).

- **Installer.** Run `SharedGPT-Setup-1.5.0-x64.exe`. The default folder is `%LOCALAPPDATA%\Programs\SharedGPT` for your Windows account. Open **Shared GPT Chat** from Start.
- **Portable ZIP.** Extract all eight files into one permanent folder and open `Общий чат GPT.exe`. The filename is the same in both languages.

## Sign in

1. If the interface is in Russian, choose **English**. Select **Sign in with ChatGPT**.
2. In the browser, sign in and choose **Get code**.
3. Paste the 10-character code into the Windows app and select **Continue**. This private code expires in three minutes.

## Invite people

Select **New chat**, enter a name and choose **Create chat**. Open **Invite → Create code → Copy code**. Send this 16-character code privately to the people you want to invite.

The invitation works for multiple people for seven days. Anyone who signs in with it can join and read the shared history. **Invite → Revoke invitation** stops new joins with that code. Creating another code also replaces the old one. Existing members keep access.

## Join someone else's chat

Select **Join with a code**, enter the 16 characters and choose **Check code**. Hyphens are optional. Check the chat name before selecting **Join chat**. Members will see your ChatGPT display name.

Before your first message, check the recipient. **Everyone in this chat** sends to the group. Select a member for private delivery.

## Updates

**From 1.4.1.** Download 1.5.0 manually. Finish your transfers. If Codex uses the old folder and the path will change, run `Disconnect Codex.cmd` there first. Close the app and Codex. [Install the new copy](#install), use the same ChatGPT account to access your chats and reconnect Codex if the folder changed.

**From 1.5.0.** Select **Updates · 1.5.0** on the sign-in screen or in the sidebar. You can read the installed version’s release notes offline. When GitHub has a newer stable release, review the changes and select **Update** or **Later**. You can turn off checks at startup and every six hours in this window.

**Update** verifies signed release information and the installer’s SHA-256, then opens setup. To keep using the portable version, download the new ZIP manually and replace all eight files in the original folder with the app and Codex closed.

[Connect Classic or Codex](https://github.com/proff8282free0-hash/SharedGPT/wiki/Classic-and-Codex) · [Files and privacy](https://github.com/proff8282free0-hash/SharedGPT/wiki/Files-and-privacy)