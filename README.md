# Crestron Community Wiki

This is a community-moderated wiki for Crestron devices and other AV programming-related topics.

## Topics

* [Modern Tools](modern-tools/) — Git, IDEs, CI/CD, console tools, remote access, and AI assistants
* [SIMPL# Pro .NET](simpl-sharp/dotnet/) — Patterns, lessons learnt, and deployment guides for .NET 6/8 development
* [4-Series](4-series/) — Programming lessons and deployment gotchas for CP4 and 4-Series hardware

## Discord Channel Tracking

The following documents are distilled from CrestronProfessionals Discord channels. Re-scan the channel and update the linked document when new lessons accumulate.

| Document | Discord channel |
|---|---|
| [4-Series Programming — Lessons Learnt](4-series/programming-lessons-learnt.md) | [#4-series-processors](https://discord.com/channels/314425881994985472/729826089282830407) |
| [General Programming — Lessons Learnt](general-programming/lessons-learnt.md) | [#general-programming-channel](https://discord.com/channels/314425881994985472/739610994170527805) |
| [Modern Tools — Lessons Learnt](modern-tools/lessons-learnt.md) | [#modern-tools](https://discord.com/channels/314425881994985472/701571672691703828) |
| [Modern Web Applications — Lessons Learnt](modern-web-applications-for-touchpanels/lessons-learnt.md) | [#html-5-css-js](https://discord.com/channels/314425881994985472/562746523499233284) |
| [SIMPL# Pro .NET — Lessons Learnt](simpl-sharp/dotnet/simpl-sharp-pro-dotnet-lessons-learnt.md) | [#simplsharp-net6-net8](https://discord.com/channels/314425881994985472/1212883338293944390) |

### Updating an existing document

1. Note the date range in the opening paragraph of the target document (e.g. "covering September 2025 to October 2026") — that is the cutoff for messages already included.
2. Open the Discord channel from the table and export messages posted **after** that cutoff. [DiscordChatExporter](https://github.com/Tyrrrz/DiscordChatExporter) works well; plain text or JSON format both work.
3. Prompt Claude with the exported messages and the existing document:
   > "Distil new lessons from these Discord messages and merge them into the existing document. Add new sections or bullet points where warranted. Update the message count and date range in the opening paragraph. Create an additional changelog document with just the updates."
4. Review the diff — keep entries grounded in the messages, not inferred from general knowledge.
5. Commit the updated files.

### Scanning a new channel

> **Tip:** Use the **Claude Code desktop app** for this workflow. It can open Discord in a browser, so Claude can read the channel directly from its URL without a manual export. The VS Code extension cannot open a browser session and requires the manual export in step 2.

1. Right-click the Discord channel → **Copy Link** to get the channel URL and note the channel ID at the end of the path.
2. **Desktop app:** paste the channel URL into Claude and ask it to read and distil the messages — skip to step 3.  
   **VS Code / other:** export the full message history with [DiscordChatExporter](https://github.com/Tyrrrz/DiscordChatExporter), then provide the exported content to Claude.
3. Create a destination file following the pattern of [4-series/programming-lessons-learnt.md](4-series/programming-lessons-learnt.md):
   - Title: `# [Topic] – Lessons Learnt`
   - Byline: date
   - Opening paragraph: message count, channel link, date range, and the standard disclaimer that these are field reports, not official documentation.
   - Thematic `##` sections with bullet points.
4. Prompt Claude with the exported messages:
   > "Distil lessons from these Discord messages into a new markdown document. Follow the format of 4-series/programming-lessons-learnt.md."
5. Save the file under the relevant topic folder (e.g. `simpl-windows/lessons-learnt.md`).
6. Add a row to the tracking table above.
7. Add the document to [SUMMARY.md](SUMMARY.md) under the appropriate section.
