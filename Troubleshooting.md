[Home](https://github.com/proff8282free0-hash/SharedGPT/wiki/Home) · [Русский](https://github.com/proff8282free0-hash/SharedGPT/wiki/Troubleshooting-RU)

# Troubleshooting

## The code doesn't work

| What you have | Where to use it |
|---|---|
| 10 characters | The Windows sign-in screen. Get a fresh private code in the browser after three minutes. |
| 16 letters and numbers | **Join with a code** after sign-in. Ask the owner for a new invitation if the old one expired, was replaced or was revoked. |
| A code beginning with `AI-` | Only your own optional private plugin page. It expires in three minutes. The Windows Classic panel does not need it. |

If you joined on the website, press **F5** in the app. Check that the browser and the app use the same account.

## Classic doesn't send

Check the panel and chat history before retrying. Classic's own reply may not reflect delivery by the panel.

- **No preview.** Open the intended shared chat. Check **Commands in Classic**, use a single command and wait for the preview before pressing Enter. Reconnect Classic after a language change.
- **Several people match.** Use the full name or `@` followed by the last six characters of the member ID shown in the Windows app. Commands support one recipient.
- **Wrong or missing file.** Check the file selected on the panel first. For multiple cards, specify the exact filename. Put filenames containing spaces in quotes. For example, `Send John file "travel plan.pdf"`.
- **No download card.** Automatic retrieval requires recognized English or Russian controls and a standard Windows Save As dialog. Save the file locally and use **＋ Choose file up to 4 GiB**. Keep the conversation open during delivery.

## Codex can't find the chat

Keep both executables in the same folder. To update a portable copy, close the apps and extract the entire ZIP into the original folder. Before moving it, run **Disconnect Codex.cmd** there. Restart Codex, then reconnect from the new folder. In a new Codex conversation, ask it to list chats through `shared-gpt-chat`. Version 1.8.2 includes an updated Codex module. If the file is in use, close Codex, retry the update and reopen Codex after installation.

## An upload stopped

Check the connection and let the automatic retries finish. If needed, retry the same draft with the original file unchanged. Check available disk space. FAT32 cannot store a file of exactly 4 GiB.

## The task arrived but there is no reply

**Delivered** means the recipient’s app received the task. **Completed** means the answer stayed on the recipient’s PC. The recipient can review the result and select **Send to author**. Check the chat history before retrying, especially if the task shows **Replied**.

Open a new empty Classic chat without plugins. Wait for the panel prompt and paste the full request, including the `Request` line. After pressing Enter, keep the same conversation open. Switching chats can interrupt the wait.

If the error recurs, note the time and the button you pressed. Open **Settings → Diagnostics**, choose **App events** and select **Save report…**. Review the file before sharing it.

## Get help

Ask a [question](https://github.com/proff8282free0-hash/SharedGPT/discussions) or [report a bug](https://github.com/proff8282free0-hash/SharedGPT/issues/new/choose). Include the version, interface language, steps and sanitized error text. Remove codes, tokens, private messages, names and personal file paths from public reports.