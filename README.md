# Local

Private AI that runs on your Mac. Local is a manager with a team of agents behind it: it does the quick things itself and hands bigger jobs to the agent that is good at them. The models run on your machine, with no account and no per-token fees.

[Download Local for macOS](https://downloads.basecompute.co/local/latest) · [Latest release notes](https://github.com/basecompute/local-releases/releases/latest)

> Requires macOS 14 or later and a Mac with Apple silicon. Windows and Linux versions are coming soon.

![Local's home screen, with the team of agents in the sidebar](assets/screenshots/home.png)

## Latest release: Local 0.2.0

Local 0.2.0 is a new app. Local now manages a team of agents that work with your mail, calendar, files and the web, ask before they act, and can run on a schedule. Meetings no longer need macOS 26, and Local updates itself from this version on.

[Read the Local 0.2.0 release notes](https://github.com/basecompute/local-releases/releases/tag/v0.2.0)

Local is signed and notarized for macOS. It installs Superfluid, Base Compute's inference server, for you.

## Get started

1. [Download the latest release](https://downloads.basecompute.co/local/latest).
2. Open the downloaded DMG and drag Local into Applications.
3. Launch Local. It checks your chip and memory and recommends a model that fits.
4. Download the model, then ask Local for anything, or hire an agent for the work you do most.

Model downloads use additional disk space; the required amount depends on the model you choose.

Moving from Local 0.1? Install 0.2.0 the same way; it replaces the earlier app. Chats, coding sessions and meetings from 0.1 do not appear in 0.2.0. They are not deleted and stay on your Mac.

## What you can do

- **Ask Local:** chat about anything. When a job suits one of your agents, Local hands it over and brings the answer back.
- **Hire a team:** Otto for email, Mia for your calendar, Felix for research with sources, Nora for slide decks and Dev for scripts and small tools in a folder you pick. Or write an agent of your own.
- **Stay in control:** for each agent and each app, you decide whether it may read, whether it may act, and whether it has to ask first.
- **Connect your apps:** Mail, Calendar, Notes and Reminders on your Mac, folders you choose, the web, Outlook, Notion, Obsidian and Slack, plus Linear, GitHub and others through MCP.
- **Schedule work:** ask for "every weekday at 8, check my inbox", or have an agent start when a new file lands in a folder.
- **Capture meetings:** Max records a meeting, transcribes it on your Mac and writes it up in the formats you choose.
- **Keep what agents make:** documents, pages and slide decks are saved as docs, and projects group the chats, files and docs that belong together.
- **Use memory you control:** view and edit what your agents remember about you. It is stored on your Mac only.
- **Track local usage:** see tokens, speed by model and the estimated cost saved compared with a cloud API.

## See more of Local

### Scheduled work

Agents run on a schedule or when a file arrives, and report back when something needs you.

![Local's Scheduled page, listing the tasks each agent runs and when](assets/screenshots/scheduled.png)

### Meetings

Choose how Max should write up a meeting, then record. The transcript is made on your Mac.

![Max asking how to summarise a meeting before recording](assets/screenshots/meetings.png)

## Privacy and offline use

Chats, agents, docs and memory are stored on your Mac, and the models run there. After downloading Local and a model, you can chat without an internet connection. Tasks that use the web or an online app need one.

Web search sends the search query to a search provider. Turn web search off in Settings if you want nothing to go out.

Cloud models are optional. You can add your own API key when a task needs a frontier model; those requests go to the provider you choose.

Sharing anonymous usage is your choice during setup, and you can change it in Settings at any time. We never see your chats, files or memory.

## Hardware guidance

The amount of unified memory determines which models your Mac can run; faster chips generate responses more quickly.

| Unified memory | Typical hardware | Best suited to |
| --- | --- | --- |
| 8–16 GB | MacBook Air and base MacBook Pro | Chat with fast, compact models, meetings, calendar, and email triage |
| 24 GB | Pro-chip MacBook Pro | Capable mid-size models, everyday agentic tasks, and short slide decks |
| 32–128 GB | Max-chip Macs, Mac Studio, and desktops | Larger open models, full agentic coding, and research with sources |

## Models and performance

Local supports open models from families including Inkling, Qwen, Llama, Gemma, Mistral, Phi, DeepSeek, and Whisper, with more available in the app.

Models run through Superfluid, Base Compute's inference stack optimised for your silicon. Local installs the build tuned for your chip.

## A server of your own

Local can use a model hosted on another computer you trust, such as a Mac Studio on your office network, so a laptop with less memory can work with a larger model. Add it in Settings under Trusted Server. Your chats then go to that computer instead of staying on your Mac.

Learn more at [basecompute.co/local](https://www.basecompute.co/local) or [join the Base Compute Discord](https://discord.gg/wQF5vQ3jpe).
